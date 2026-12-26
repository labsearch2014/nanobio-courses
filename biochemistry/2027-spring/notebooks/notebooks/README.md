# 생화학 실습 노트북 안내 (Biochemistry Notebooks)

이 폴더에는 *Lehninger Principles of Biochemistry*의 생화학적 표준상태($\text{pH } 7.0$, $298.15\text{ K}$, 용질 $1\text{ M}$, 순수 액체 $\text{H}_2\text{O}$ 활성도 $1$)를 기준으로 자유에너지와 반응 평형을 계산하는 실습 노트북이 들어 있습니다.

## 노트북 목록

| 파일 | 주제 | 실행 |
| :--- | :--- | :--- |
| [`gibbs_free_energy_lehninger.ipynb`](gibbs_free_energy_lehninger.ipynb) | $\Delta G^{\circ\prime} \leftrightarrow K'_{\text{eq}}$ 변환, 반응지수 $Q$, 짝지어진 반응(Hexokinase) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/labsearch2014/nanobio-courses/blob/main/biochemistry/2027-spring/notebooks/gibbs_free_energy_lehninger.ipynb) |

## 핵심 이론 요약

### 1. 반응지수 $Q$ (Reaction Quotient)
일반 반응 $a\text{A} + b\text{B} \rightleftharpoons c\text{C} + d\text{D}$에서 **현재 시점의 생성물·반응물 농도 비율**을 뜻하는 무차원 값입니다.

$$Q = \frac{[\text{C}]^c[\text{D}]^d}{[\text{A}]^a[\text{B}]^b}$$

- 순수 액체/용매($\text{H}_2\text{O}$)는 활성도 $1$로 취급하므로 $Q$ 계산에서 제외합니다.
- 레닌저 생화학의 $\Delta G^{\circ\prime}$에는 이미 $\text{pH } 7.0$($[\text{H}^+] = 10^{-7}\text{ M}$) 조건이 반영되어 있으므로, $Q$에 $[\text{H}^+]$를 따로 넣지 않습니다.

### 2. $Q$와 평형상수 $K'_{\text{eq}}$의 차이
- **$K'_{\text{eq}}$:** 반응이 평형에 도달했을 때의 고정된 비율 (온도·조건에 의존)
- **$Q$:** 지금 이 순간(또는 주어진 세포내 조건)의 실제 농도 비율

### 3. $\Delta G$와의 관계
$$\Delta G = \Delta G^{\circ\prime} + RT \ln Q$$

- **$Q < K'_{\text{eq}}$ ($\Delta G < 0$):** 정반응 유리
- **$Q = K'_{\text{eq}}$ ($\Delta G = 0$):** 평형 상태
- **$Q > K'_{\text{eq}}$ ($\Delta G > 0$):** 역반응 유리

### 4. 주의 사항
- $\Delta G^{\circ\prime}$는 고정된 $\text{pH}$, $\text{Mg}^{2+}$ 농도, 이온 강도 조건의 교재 표값 기반 개념 확인용입니다.
- 실제 세포 구획의 자유에너지는 온도($T$)와 실제 농도 조건에 따라 달라집니다.
