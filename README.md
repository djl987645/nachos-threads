# Nachos Thread Synchronization

**Nachos (Not Another Completely Heuristic Operating System) — 스레드 및 동기화 프로젝트**

## 개요
교육용 OS 프레임워크인 Nachos 환경에서의 스레드(Thread) 생성/관리 및 동기화(Synchronization) 기법 구현. 운영체제 커널 레벨의 병렬 프로그래밍 이해를 목표로 함.

## 기술 스택
- 언어: **Java**
- 프레임워크: Nachos 5.0j (UC Berkeley)
- 개념: Thread, Semaphore, Lock, Join, Condition Variable

## 주요 구현

### ThreadedKernel.java
- Nachos 커널 초기화 및 스레드 스케줄링
- 멀티스레드 환경에서의 동기화 기본 구조
- `KThread`, `Semaphore`를 활용한 스레드 제어

### intlockTest.java
- Interrupt-safe Lock 구현 및 테스트
- 인터럽트 비활성화(en/dis) 기반의 원자적 연산 구현
- `SpinLock` 또는 `Mutex` 동작 검증

### joinTest.java
- 스레드 `join()` 동작 구현 및 테스트
- 부모 스레드가 자식 스레드의 종료를 대기하는 메커니즘
- Condition Variable을 활용한 Join 구현

## 폴더 구조
- `ThreadedKernel.java` — Nachos 커널 메인 (스레드 관리)
- `intlockTest.java` — 인터럽트 기반 Lock 구현/테스트
- `joinTest.java` — Thread Join 구현/테스트

## 실행 방법
```bash
# Nachos 환경에서 실행
cd nachos/
javac -cp . nachos/threads/ThreadedKernel.java
nachos nachos.threads.ThreadedKernel -t
```

## 배운 점 / 강조점
- 운영체제 스레드 스케줄링 이해 (Round-Robin, Priority)
- 동기화 프리미티브 구현 (Semaphore, Lock, Condition Variable)
- 인터럽트 비활성화 기반의 critical section 보호
- Join 세마포어 패턴을 통한 스레드 동기화
- Nachos 커널 구조와 가상 머신 개념
