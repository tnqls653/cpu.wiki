###  CPU (Central Processing Unit)

CPU = 컴퓨터의 두뇌.

명령어를 해석하고 실행한다.

**<구성>**

* ALU (Arithmetic Logic Unit, 산술논리장치)

CPU의 계산 담당.

덧셈, 뺄셈, 곱셈 같은 산술 연산 + AND, OR, XOR 같은 논리 연산 수행.

결과를 레지스터에 저장하거나 메모리로 전달.

* 제어장치 (CU, Control Unit)

CPU가 명령어를 읽고 해석하도록 지시.

ALU, 레지스터, 메모리 등 CPU 내부 장치를 제어.

프로그램 카운터(PC), 명령어 레지스터(IR)와 협력.

* 레지스터 (Registers)

CPU 내부의 초고속 임시 저장소.

**<종류 예시>**

- **일반 목적 레지스터**: 연산 결과 임시 저장 (R1, R2 등)

- **프로그램 카운터(PC)**: 다음 실행 명령어 주소 저장

- **명령어 레지스터(IR)**: 현재 실행 중인 명령어 저장

- **버퍼 레지스터(MBR/MDR)**: 메모리 <-> CPU 데이터 전송 임시 저장
<img width="300" height="300" alt="ChatGPT Image 2025년 9월 18일 오후 08_30_58" src="https://github.com/user-attachments/assets/cc251aa8-198a-4aa5-91ed-2aa898106f05" />
## 코드 -> 어셈블리어 과정 (c = a + b;)

* C 코드 작성
```
int a = 2, b = 3, c;
c = a + b;

```
* 컴파일 (Compiler) -> (gpt이용)

고수준 언어(C)를 어셈블리어로 변환

예: (간단화된 가상 어셈블리어)
```
MOV R1, a    ; 레지스터 R1 ← 변수 a 값
MOV R2, b    ; 레지스터 R2 ← 변수 b 값
ADD R3, R1, R2 ; R3 = R1 + R2
MOV c, R3    ; 변수 c ← R3 값 저장

```
* 어셈블 (Assembler)

어셈블리어 → 기계어(0과 1의 코드) 변환 -> (gpt이용)
```
1000101100000001   (MOV R1, a)
1000101100000010   (MOV R2, b)
0000000100100011   (ADD R3, R1, R2)
1000101100000011   (MOV c, R3)

```
* 실행

CPU는 프로그램 카운터가 가리키는 메모리에서 명령어 읽음 (fetch)

명령어 레지스터에 저장 (decode)

ALU에서 연산 수행 (execute)

결과를 레지스터나 메모리에 저장