---
title: "[Spring Batch] Retry와 Skip 내결함성 알아보기"
date: 2026-12-11 00:00:00 +0900
categories: [Language/Programming]
tags: [Spring Batch, faultTolerant, Retry, Skip, RetryTemplate, SkipPolicy, 청크 스캐닝]
---

스프링 배치에서는 간단한 설정만으로 내결함성 기능을 제공한다.

내결함성이란 "결함을 허용한다"는 의미로, 배치 도중 예외가 발생하면 배치를 바로 종료하는 게 아니라 설정한 기준에 따라 재시도하거나 건너뛰면서 계속 처리할 수 있게 해주는 기능이다.

다들 알겠지만 스프링 배치에는 태스클릿 방식과 청크 방식이 있는데, 태스클릿 방식은 내결함성 기능을 공식적으로 지원하지 않아서 `execute()` 안에서 직접 구현해야 한다.

반면 청크 방식은 설정 몇 줄이면 된다. 어떻게 설정하는지, 그리고 내부에서는 어떻게 동작하는지 확인해보자.

참고로 이 글은 스프링 배치 6.0.4(스프링 부트 4.1) 기준이다. 6부터 청크 스텝 구현체가 `ChunkOrientedStep`으로 바뀌면서 내결함성 동작도 이전 버전과 달라진 부분이 있다.

## 1. 내결함성 활성화

`StepBuilder`에서 `faultTolerant()`를 호출하면 내결함성 기능이 켜진다.
호출하지 않으면 `retry()`, `skip()`을 아무리 설정해도 동작하지 않는다.

```java
@Bean
public Step faultTolerantTestStep(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("faultTolerantTestStep", jobRepository)
            .<Integer, Integer>chunk(3)
            .transactionManager(transactionManager)
            .reader(reader)
            .processor(processor)
            .writer(writer)
            .faultTolerant()                      // 내결함성 기능 활성화
            .retry(RetryableDemoException.class)  // 재시도할 예외
            .retryLimit(2)                        // 최대 재시도 횟수
            .skip(SkippableDemoException.class)   // 건너뛸 예외
            .skipLimit(3)                         // 최대 건너뛰기 횟수
            .build();
}
```

내부를 보면 `faultTolerant`라는 boolean 필드 하나로 동작이 갈린다. 기본값은 `false`이고, `faultTolerant()`를 호출해야 `true`가 된다.

```java
// ChunkOrientedStepBuilder
private boolean faultTolerant; // 기본값 false

public ChunkOrientedStepBuilder<I, O> faultTolerant() {
    this.faultTolerant = true;
    return this;
}

public ChunkOrientedStep<I, O> build() {
    // ...
    chunkOrientedStep.setFaultTolerant(this.faultTolerant);
    // ...
}
```

`ChunkOrientedStep`은 read / process / write 할 때마다 이 값을 확인한다.
`true`면 `RetryTemplate`으로 감싸서 실행하니까 재시도와 건너뛰기가 적용되고, `false`면 그냥 호출하니까 예외가 나는 순간 청크가 롤백되고 Step이 실패한다.

```java
// ChunkOrientedStep (process 기준, read / write도 같은 구조)
private O doProcess(I item) throws Exception {
    if (this.faultTolerant) {
        return this.retryTemplate.execute(() -> itemProcessor.process(item));
    }
    return this.itemProcessor.process(item);
}
```

## 2. 재시도(Retry) 설정 → RetryPolicy

- `retry()`: 어떤 예외를 재시도할 것인가?
- `retryLimit()`: 몇 번까지 재시도할 것인가?

이 두 값은 `build()` 할 때 `RetryPolicy` 객체로 만들어진다.

```java
// ChunkOrientedStepBuilder.build()
if (this.retryPolicy == null) {
    if (!this.retryableExceptions.isEmpty() || this.retryLimit > 0) {
        Set<Class<? extends Throwable>> exceptions = this.retryableExceptions.isEmpty()
                ? Set.of(Exception.class) : this.retryableExceptions;
        this.retryPolicy = RetryPolicy.builder().maxRetries(this.retryLimit).includes(exceptions).build();
    } else {
        this.retryPolicy = throwable -> false;
    }
}
chunkOrientedStep.setRetryPolicy(this.retryPolicy);
```

코드를 보면 설정 조합에 따라 결과가 조금씩 다르다.

- 둘 다 설정하지 않으면 `throwable -> false`가 들어간다. 어떤 예외도 재시도하지 않는다는 뜻이다.
- `retryLimit()`만 설정하면 `Exception.class` 전체가 재시도 대상이 된다.
- `retry()`만 설정하면 `retryLimit`이 기본값 0이라 재시도가 일어나지 않는다. 그러니 둘은 같이 설정하자.

### retryPolicy()로 직접 주입하기

재시도 정책을 더 세밀하게 설정하고 싶다면 `retry()`, `retryLimit()` 대신 `retryPolicy()`로 `RetryPolicy`를 직접 넣어주면 된다.
위 `build()` 코드를 보면 `retryPolicy`가 이미 있을 때는 새로 만들지 않기 때문에, 이 경우 `retry()`, `retryLimit()` 설정은 쓰이지 않는다.

```java
@Bean
public Step testStep(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    RetryPolicy retryPolicy = RetryPolicy.builder()
            .includes(RetryableDemoException.class) // 재시도할 예외
            .maxRetries(2)                          // 최초 1번 + 재시도 2번
            .delay(Duration.ofMillis(100))          // 첫 재시도 전 대기 시간
            .multiplier(2)                          // 재시도할 때마다 대기 시간 2배 (100ms -> 200ms)
            .maxDelay(Duration.ofSeconds(1))        // 대기 시간 상한
            .build();

    return new StepBuilder("testStep", jobRepository)
            .<Integer, Integer>chunk(3)
            .transactionManager(transactionManager)
            .reader(testReader)
            .processor(testProcessor)
            .writer(testWriter)
            .faultTolerant()
            .retryPolicy(retryPolicy)
            .build();
}
```

이 외에도 `excludes()`(재시도에서 뺄 예외), `predicate()`(조건식으로 판단), `jitter()`, `timeout()` 같은 설정이 있다.

## 3. RetryListener

재시도 직전, 재시도 성공 / 실패, 재시도를 다 썼을 때 호출되는 리스너다. 로그를 남기거나 알림을 보내는 용도로 쓰면 된다.

5 버전까지는 spring-retry의 `RetryListener`를 썼는데, 6부터는 스프링 프레임워크 7에 들어간 `org.springframework.core.retry.RetryListener`를 쓴다.

```java
public class MyRetryListener implements RetryListener {

    @Override
    public void beforeRetry(RetryPolicy retryPolicy, Retryable<?> retryable) {
        // 재시도 직전 (첫 시도 전에는 호출되지 않는다)
    }

    @Override
    public void onRetrySuccess(RetryPolicy retryPolicy, Retryable<?> retryable, Object result) {
        // 재시도에 성공했을 때
    }

    @Override
    public void onRetryFailure(RetryPolicy retryPolicy, Retryable<?> retryable, Throwable throwable) {
        // 재시도에 실패했을 때 (첫 시도 실패에는 호출되지 않는다)
    }

    @Override
    public void onRetryPolicyExhaustion(RetryPolicy retryPolicy, Retryable<?> retryable, RetryException exception) {
        // 재시도를 다 썼을 때
        // exception.getRetryCount()로 재시도 횟수, getCause()로 원래 예외를 꺼낼 수 있다
    }
}
```

```java
.faultTolerant()
.retry(RetryableDemoException.class)
.retryLimit(2)
.retryListener(new MyRetryListener())
```

## 4. 건너뛰기(Skip) 설정 → SkipPolicy

- `skip()`: 건너뛸 예외를 지정
- `skipLimit()`: 최대 건너뛰기 횟수 (기본값 10)

이 값들도 `build()` 할 때 `SkipPolicy` 객체로 만들어진다.

```java
// ChunkOrientedStepBuilder.build()
if (this.skipPolicy == null) {
    if (!this.skippableExceptions.isEmpty() || this.skipLimit > 0) {
        this.skipPolicy = new LimitCheckingExceptionHierarchySkipPolicy(this.skippableExceptions, this.skipLimit);
    } else {
        this.skipPolicy = new NeverSkipItemSkipPolicy();
    }
}
chunkOrientedStep.setSkipPolicy(this.skipPolicy);
```

이 코드만 보면 아무것도 설정하지 않았을 때 `NeverSkipItemSkipPolicy`가 쓰일 것 같은데, 실제로는 그렇지 않다. 필드 선언부를 보면 이유가 나온다.

```java
// ChunkOrientedStepBuilder
private final Set<Class<? extends Throwable>> skippableExceptions = new HashSet<>(); // 기본값: 빈 Set
private long skipLimit = 10;                                                         // 기본값: 10

public ChunkOrientedStepBuilder<I, O> skipLimit(long skipLimit) {
    Assert.isTrue(skipLimit > 0, "skipLimit must be positive"); // 0 이하는 설정 불가
    this.skipLimit = skipLimit;
    return this;
}
```

`skipLimit`은 기본값이 10이고, 0 이하로는 설정할 수도 없다. 그래서 `skipLimit > 0` 조건이 항상 참이 되고, 빌더로 만들면 무조건 `LimitCheckingExceptionHierarchySkipPolicy`가 쓰인다.
그렇다고 아무 예외나 건너뛰는 건 아니다. `skip()`을 설정하지 않으면 건너뛸 예외 목록이 비어 있어서, 결국 어떤 예외도 건너뛰지 않는다.

`LimitCheckingExceptionHierarchySkipPolicy`가 건너뛸지 판단하는 로직은 이렇다.

```java
// LimitCheckingExceptionHierarchySkipPolicy
public boolean shouldSkip(Throwable t, long skipCount) {
    boolean isSkippable = isSkippable(t);   // skip()으로 지정한 예외(하위 타입 포함)인지
    if (skipCount < 0) {
        return isSkippable;                 // 횟수는 보지 않고 예외 타입만 확인
    }
    if (!isSkippable) {
        return false;                       // 건너뛸 수 없는 예외 → Step 실패
    }
    if (skipCount >= skipLimit) {
        throw new SkipLimitExceededException(skipLimit, t); // 한도 초과 → Step 실패
    }
    return true;
}
```

- 예외 타입은 하위 타입까지 같이 본다. `skip(RuntimeException.class)`로 설정하면 런타임 예외는 전부 건너뛴다.
- `skipLimit(3)`이면 3건까지는 건너뛰고, 4번째에서 `SkipLimitExceededException`이 터지면서 Step이 실패한다.

### skipPolicy()로 직접 주입하기

`RetryPolicy`와 마찬가지로 `skip()`, `skipLimit()` 대신 `skipPolicy()`로 `SkipPolicy`를 직접 넣을 수도 있다.
`SkipPolicy`는 `shouldSkip()` 메서드 하나뿐인 인터페이스라서, 원하는 조건으로 구현만 해주면 된다.

```java
public interface SkipPolicy {
    // true면 건너뛰고, false면 건너뛰지 않는다 (Step 실패)
    boolean shouldSkip(Throwable t, long skipCount) throws SkipLimitExceededException;
}
```

```java
public class MySkipPolicy implements SkipPolicy {

    private static final long SKIP_LIMIT = 3;

    @Override
    public boolean shouldSkip(Throwable t, long skipCount) {
        // 건너뛸 예외가 아니면 건너뛰지 않는다
        if (!(t instanceof SkippableDemoException)) {
            return false;
        }
        // Step 전체에서 3건까지만 건너뛴다
        return skipCount < SKIP_LIMIT;
    }
}
```

```java
@Bean
public Step testStep(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("testStep", jobRepository)
            .<Integer, Integer>chunk(3)
            .transactionManager(transactionManager)
            .reader(testReader)
            .processor(testProcessor)
            .writer(testWriter)
            .faultTolerant()
            .skipPolicy(new MySkipPolicy()) // 직접 넣으면 skip(), skipLimit() 설정은 쓰이지 않는다
            .build();
}
```

## 5. SkipListener

건너뛴 아이템을 어떻게 처리할지 정할 수 있는 리스너다. 보통 건너뛴 아이템을 별도 테이블이나 파일에 남겨두고, 나중에 따로 처리하는 식으로 많이 쓴다.

```java
public class MySkipListener implements SkipListener<Integer, Integer> {

    @Override
    public void onSkipInRead(Throwable t) {
        // reader에서 건너뛰었을 때 (읽지 못했으니 아이템 없이 예외만 받는다)
    }

    @Override
    public void onSkipInProcess(Integer item, Throwable t) {
        // processor에서 건너뛰었을 때
    }

    @Override
    public void onSkipInWrite(Integer item, Throwable t) {
        // writer에서 건너뛰었을 때
    }
}
```

```java
.faultTolerant()
.skip(SkippableDemoException.class)
.skipLimit(3)
.skipListener(new MySkipListener())
```

## 6. 재시도와 건너뛰기 동작 방식

### RetryTemplate

재시도는 `RetryTemplate`이 담당한다. 6부터는 spring-retry가 아니라 스프링 프레임워크 7에 새로 들어온 `org.springframework.core.retry.RetryTemplate`을 쓴다.

`faultTolerant()`가 켜져 있으면 read / process / write 모두 `RetryTemplate`을 거친다. 그리고 재시도가 끝나면 건너뛰기로 이어지는데, process 코드를 보면 흐름이 잘 보인다.

```java
// ChunkOrientedStep (process 기준, read도 같은 구조이고 write는 아래 scan에서 설명)
private O processItem(I item, StepContribution contribution) throws Exception {
    try {
        return doProcess(item);
    } catch (Exception exception) {
        if (this.faultTolerant && exception instanceof RetryException retryException) {
            // 재시도 대상이 아니거나 재시도를 다 쓴 경우 → 건너뛸지 판단
            doSkipInProcess(item, retryException, contribution);
            return null; // 건너뛴 아이템은 청크에서 빠진다
        }
        throw exception;
    }
}

private O doProcess(I item) throws Exception {
    if (this.faultTolerant) {
        return this.retryTemplate.execute(() -> itemProcessor.process(item)); // 재시도 실패 시 RetryException
    }
    return this.itemProcessor.process(item);
}

private void doSkipInProcess(I item, RetryException retryException, StepContribution contribution) {
    Throwable cause = retryException.getCause(); // 원래 발생한 예외
    if (this.skipPolicy.shouldSkip(cause, contribution.getStepSkipCount())) {
        this.compositeSkipListener.onSkipInProcess(item, cause); // SkipListener 호출
        contribution.incrementProcessSkipCount();
    } else {
        throw new NonSkippableProcessException("Skip policy rejected skipping item", cause); // Step 실패
    }
}
```

순서대로 정리하면 이렇다.

1. `RetryTemplate`이 `RetryPolicy`에 따라 재시도한다.
2. 재시도 대상이 아닌 예외거나 재시도를 다 쓰면 `RetryException`이 던져진다.
3. `ChunkOrientedStep`은 `RetryException`에서 원래 예외(`getCause()`)를 꺼내 `SkipPolicy`에 넘기고, 건너뛸지 결정한다.
4. 건너뛸 수 없는 예외면 Step이 실패한다.

### 재시도 카운트 단위

`ChunkOrientedStep`은 reader / processor / writer의 메서드 호출 한 번을 그대로 `RetryTemplate.execute()`에 넘긴다.
`RetryTemplate`은 넘겨받은 작업 하나를 재시도하고, 재시도 횟수도 `execute()`가 호출될 때마다 새로 센다.
결국 `execute()`에 넘긴 메서드 호출 한 번이 그대로 재시도 카운트 단위가 된다.

#### reader에서 재시도

```java
// ChunkOrientedStep
private I doRead() throws Exception {
    return this.retryTemplate.execute(() -> itemReader.read());
}
```

`read()` 한 번이 재시도 단위라서 아이템 1건마다 재시도 횟수를 센다.
재시도할 때 롤백은 없고, 같은 트랜잭션 안에서 `read()`를 다시 호출한다.

#### processor에서 재시도

```java
// ChunkOrientedStep
private O doProcess(I item) throws Exception {
    return this.retryTemplate.execute(() -> itemProcessor.process(item));
}
```

`process(item)` 한 번이 재시도 단위라서 이것도 아이템 1건마다 센다.
아이템 2번이 재시도를 2번 썼다고 해서 아이템 3번의 기회가 줄어들지 않는다는 뜻이다.

재시도할 때 롤백은 없고, 같은 트랜잭션 안에서 실패한 아이템만 바로 다시 처리한다. 앞에서 이미 처리한 아이템을 다시 처리하지는 않는다.

#### writer에서 재시도

```java
// ChunkOrientedStep
private void doWrite(Chunk<O> chunk) throws Exception {
    this.retryTemplate.execute(() -> itemWriter.write(chunk));
}
```

writer는 `write(chunk)` 한 번이 재시도 단위라서 청크 1개마다 센다.
재시도할 때도 실패한 아이템만 다시 쓰는 게 아니라 청크 전체를 다시 `write()` 한다.

여기서 주의할 점이 있다. 실패하기 전에 이미 저장한 아이템이 있으면 재시도할 때 **중복으로 저장**된다.

이유는 트랜잭션 경계와 재시도 위치를 보면 알 수 있다.

```java
// ChunkOrientedStep
protected void doExecute(StepExecution stepExecution) {
    // 청크 하나를 트랜잭션 하나로 처리한다
    transactionTemplate.executeWithoutResult(status -> processChunkSequentially(status, contribution, stepExecution));
}

private void processChunkSequentially(TransactionStatus status, StepContribution contribution, StepExecution stepExecution) {
    try {
        Chunk<I> inputChunk = readChunk(contribution);
        Chunk<O> processedChunk = processChunk(inputChunk, contribution);
        writeChunk(processedChunk, contribution); // 재시도는 이 안에서 일어난다
    } catch (Exception e) {
        status.setRollbackOnly(); // 롤백은 재시도를 다 쓰고 예외가 여기까지 나왔을 때만
        // ...
    }
}

private void doWrite(Chunk<O> chunk) throws Exception {
    this.retryTemplate.execute(() -> itemWriter.write(chunk)); // 같은 트랜잭션 안에서 write(chunk)를 다시 호출
}
```

재시도는 트랜잭션 안쪽에서 `write(chunk)`를 다시 호출할 뿐이고, 롤백은 재시도가 모두 실패해서 예외가 밖으로 나왔을 때만 일어난다.
그래서 `[4, 5, 6]`을 쓰다가 4, 5를 저장한 뒤 5에서 예외가 나면, 4와 5가 롤백되지 않은 상태에서 `write([4, 5, 6])`가 다시 호출되고 4, 5가 한 번 더 저장된다.

그래서 writer에 재시도를 걸 거라면 같은 데이터를 여러 번 써도 결과가 같도록(upsert 등) 만들어두는 게 좋다.

재시도를 다 쓰면 청크를 롤백하고, 건너뛸 수 있는 예외라면 scan 모드로 넘어간다. scan은 아래에서 따로 다룬다.

| 단계 | RetryTemplate에 넘기는 작업 | 재시도 카운트 단위 |
|---|---|---|
| read | `itemReader.read()` | 아이템 1건 |
| process | `itemProcessor.process(item)` | 아이템 1건 |
| write | `itemWriter.write(chunk)` | 청크 1개 |

### 건너뛰기 카운트 단위

건너뛰기 횟수는 Step 단위로 센다.

```java
// ChunkOrientedStep
private void doSkipInProcess(I item, RetryException retryException, StepContribution contribution) {
    Throwable cause = retryException.getCause();
    if (this.skipPolicy.shouldSkip(cause, contribution.getStepSkipCount())) { // Step 전체 건너뛰기 횟수를 넘긴다
        this.compositeSkipListener.onSkipInProcess(item, cause);
        contribution.incrementProcessSkipCount();
    } else {
        throw new NonSkippableProcessException("Skip policy rejected skipping item", cause);
    }
}
```

`shouldSkip()`에 넘기는 `contribution.getStepSkipCount()`는 이번 청크에서 건너뛴 횟수에 이전 청크까지 Step에서 건너뛴 횟수를 더한 값이고, read / process / write도 나누지 않고 전부 합친다. read와 write도 똑같이 이 값을 넘긴다.

그래서 `skipLimit(3)`은 청크마다 3건이 아니라, Step 전체에서 read / process / write를 합쳐 3건까지라는 뜻이다.

### 단계별 건너뛰기 동작

| 단계 | 건너뛰기 동작 | 트랜잭션 |
|---|---|---|
| read | 해당 아이템 없이 다음 `read()` 계속 | 롤백 없음 |
| process | 해당 아이템만 청크에서 빼고 계속 | 롤백 없음 |
| write | 청크 롤백 후 scan 모드로 1건씩 다시 쓰기 | 롤백 후 아이템마다 새 트랜잭션 |

read와 process는 아이템 1건씩 호출되니까 문제가 된 아이템만 빼면 끝이다.

문제는 write다. `write()`는 청크를 통째로 받기 때문에 예외가 나도 청크 안의 어떤 아이템 때문인지 알 수가 없다.
그래서 청크 안의 아이템을 하나씩 직접 써보면서 예외를 일으키는 아이템을 찾아내는데, 이 과정을 청크 스캐닝(scan)이라고 한다.

1. write 재시도를 다 쓰고, 원래 예외가 건너뛸 수 있는 예외면 scan 모드에 들어간다.
2. 지금 청크의 트랜잭션을 롤백한다. 같은 청크의 다른 아이템이 저장한 데이터도 같이 롤백된다.
3. 다음 트랜잭션부터 아이템을 1건씩, 각각 별도 트랜잭션으로 다시 `write()` 한다.
4. 실패한 아이템은 건너뛰고(`onSkipInWrite` 호출) 그 트랜잭션만 롤백한다. 나머지 아이템은 커밋된다.
5. 청크의 아이템을 다 처리하면 scan 모드를 빠져나와 다음 청크를 읽는다.

scan 중에는 reader와 processor를 다시 호출하지 않는다. 이미 가공된 아이템으로 `write()`만 다시 한다.

#### 스캐닝 주의할 점

**비용이 비싸다**

청크 크기만큼 한 번에 쓰던 걸 아이템 1건마다 트랜잭션을 열고 커밋하면서 다시 쓰는 거라, 청크가 클수록 비용이 커진다.
그래서 writer에서 데이터 오류로 건너뛰기가 일어나지 않도록, processor에서 최대한 검증하고 걸러서 넘겨주는 게 좋다.
process 단계에서 건너뛰면 롤백도 scan도 없이 그 아이템만 빠지기 때문이다.

**멱등하게 설계해야 한다**

DB처럼 트랜잭션으로 묶이는 곳에 쓴다면, 처음 실패한 `write(chunk)`에서 저장한 데이터는 롤백되니까 scan으로 다시 써도 문제가 없다.
하지만 파일이나 외부 API, 메시지 큐처럼 트랜잭션 롤백으로 되돌릴 수 없는 곳에 쓴다면, 처음 실패할 때 이미 나간 데이터가 scan에서 한 번 더 나가면서 중복이 생길 수 있다.
writer 재시도와 마찬가지로, 같은 데이터를 여러 번 써도 결과가 같도록 멱등하게 설계해두자.

## 정리

- 청크 방식에서는 `faultTolerant()`를 호출해야 재시도와 건너뛰기가 동작한다.
- 재시도를 먼저 하고, 재시도할 수 없거나 재시도를 다 쓰면 그때 건너뛸지 판단한다.
- 재시도 횟수는 read / process는 아이템 1건, write는 청크 1개 단위로 세고, 건너뛰기 횟수는 Step 전체를 합쳐서 센다.
- read / process는 롤백 없이 그 아이템만 재시도하거나 뺀다. write는 재시도할 때 청크 전체를 롤백 없이 다시 쓰고, 건너뛸 때는 청크를 롤백한 뒤 scan으로 1건씩 다시 쓴다.
- 그래서 writer는 같은 데이터를 여러 번 써도 괜찮도록 멱등하게 만들고, 데이터 오류는 가능하면 processor에서 미리 걸러주자.
