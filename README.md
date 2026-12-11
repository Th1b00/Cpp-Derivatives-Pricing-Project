<div align="center">

# C++ Derivatives Pricing Project

### ESILV · Financial Engineering · 2026

**Implementation of financial derivatives pricing models using C++ and object-oriented programming.**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual_Studio_2022-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat-square)
![Academic Project](https://img.shields.io/badge/Academic_Project-ESILV-blue?style=flat-square)

</div>

---

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Project Modules](#-project-modules)
- [Getting Started](#-getting-started)
- [Repository Structure](#-repository-structure)
- [Class Architecture](#-class-architecture)
- [Usage Example](#-usage-example)
- [Mathematical Background](#-mathematical-background)
- [Results](#-results)
- [Technologies & Concepts](#️-technologies--concepts)
- [Team Members](#-team-members)
- [References](#-references)

---

## 📖 About the Project

This project is developed as part of the **C++ for Finance** course at **ESILV — École Supérieure d'Ingénieurs Léonard de Vinci**, during the fourth year of the Financial Engineering program.

The objective is to design and implement financial derivatives pricing models in C++, combining **financial mathematics, numerical methods, and object-oriented programming**.

The project covers analytical pricing, binomial tree methods, Monte Carlo simulations, and early exercise features.

---

## 🚀 Project Modules

The project is organized into four main parts:

| Module | Model | Description |
|:---:|---|---|
| **I** | Black-Scholes | European Call & Put pricing and Delta calculation |
| **II** | Cox-Ross-Rubinstein | Binomial tree pricing of European vanilla and digital options |
| **III** | Monte Carlo | Stochastic simulation, Asian options and confidence intervals |
| **IV** | American Options | Early exercise optimization and Black-Scholes approximation |

### Project Architecture

```mermaid
flowchart TD
    A["C++ Derivatives Pricing"]
    A --> B["I. Black-Scholes"]
    A --> C["II. CRR Binomial Tree"]
    A --> D["III. Monte Carlo"]
    A --> E["IV. American Options"]

    B --> F["European Options"]
    C --> G["Vanilla & Digital Options"]
    D --> H["European & Asian Options"]
    E --> I["Early Exercise"]

    style A fill:#1e3a5f,color:#fff,stroke:#1e3a5f
    style B fill:#2563eb,color:#fff,stroke:#2563eb
    style C fill:#2563eb,color:#fff,stroke:#2563eb
    style D fill:#2563eb,color:#fff,stroke:#2563eb
    style E fill:#2563eb,color:#fff,stroke:#2563eb
```

---

## ⚙️ Getting Started

### Prerequisites

- Microsoft Visual Studio 2022 (with the *Desktop development with C++* workload)
- *or* any C++17 compiler (g++, clang++)

### Build & Run with Visual Studio

1. Clone the repository:
   ```bash
   git clone https://github.com/Th1b00/Cpp-Derivatives-Pricing-Project.git
   ```
2. Open `DerivativesPricing/DerivativesPricing.sln` in Visual Studio 2022.
3. Build and run the project (`Ctrl + F5`).

### Build & Run from the command line

```bash
cd DerivativesPricing
g++ -std=c++17 -O2 *.cpp -o pricer
./pricer
```

### Interactive menu

The program opens a menu to run each test:

```
========================================
      DERIVATIVES PRICING PROJECT
========================================
1 - Test 1: Black-Scholes, CRR and BinaryTree
2 - Test 2: Monte Carlo
3 - Test 3: American options
0 - Exit
```

| Test | What it checks |
|:---:|---|
| **1** | Black-Scholes price & delta, CRR tree vs closed-form price (European vanilla and digital options), `BinaryTree<T>` display |
| **2** | Monte Carlo pricing of European vanilla, digital and Asian options until the 95% confidence interval width is below `1e-2` |
| **3** | CRR pricing of European and American options (early exercise) |

---


---

## 🧩 Class Architecture

```mermaid
classDiagram
    Option <|-- EuropeanVanillaOption
    Option <|-- EuropeanDigitalOption
    Option <|-- AsianOption
    Option <|-- AmericanOption
    EuropeanVanillaOption <|-- CallOption
    EuropeanVanillaOption <|-- PutOption
    EuropeanDigitalOption <|-- EuropeanDigitalCallOption
    EuropeanDigitalOption <|-- EuropeanDigitalPutOption
    AsianOption <|-- AsianCallOption
    AsianOption <|-- AsianPutOption
    AmericanOption <|-- AmericanCallOption
    AmericanOption <|-- AmericanPutOption

    class Option{
        <<abstract>>
        -double _expiry
        +getExpiry() double
        +payoff(double price) double*
        +payoffPath(vector~double~ path) double
        +isAsianOption() bool
        +isAmericanOption() bool
    }

    class BlackScholesPricer{
        +operator()() double
        +delta() double
    }

    class CRRPricer{
        -BinaryTree~double~ _tree
        -BinaryTree~bool~ _exercise
        +compute() void
        +get(int n, int i) double
        +getExercise(int n, int i) bool
        +operator()(bool closed_form) double
    }

    class BlackScholesMCPricer{
        -int _nbPaths
        +generate(int nb_paths) void
        +operator()() double
        +confidenceInterval() vector~double~
    }

    class MT{
        <<singleton>>
        +rand_unif() double
        +rand_norm() double
    }

    BlackScholesPricer --> Option
    CRRPricer --> Option
    BlackScholesMCPricer --> Option
    BlackScholesMCPricer ..> MT
```

**Key design choices**

- `Option` is an **abstract class**: each option type only overrides `payoff()` (or `payoffPath()` for Asian options).
- Pricers work on an `Option*` pointer, so the **same pricer prices any option type** through polymorphism.
- `BinaryTree<T>` is a **template class**, reused for prices (`double`) and exercise decisions (`bool`).
- `MT` wraps `std::mt19937` as a **singleton**, so all simulations share one random generator.
- Invalid tree indices raise `std::out_of_range` exceptions.

---

## 💻 Usage Example

```cpp
double S0 = 95., K = 100., T = 0.5, r = 0.02, sigma = 0.2;

// European call
CallOption call(T, K);

// I. Black-Scholes closed form
BlackScholesPricer bs(&call, S0, r, sigma);
std::cout << "BS price = " << bs() << ", delta = " << bs.delta() << std::endl;

// II. CRR binomial tree (N = 150 steps)
CRRPricer crr(&call, 150, S0, r, sigma);
std::cout << "CRR price = " << crr() << std::endl;
std::cout << "CRR closed formula = " << crr(true) << std::endl;

// III. Monte Carlo
BlackScholesMCPricer mc(&call, S0, r, sigma);
mc.generate(100000);
std::vector<double> ci = mc.confidenceInterval();
std::cout << "MC price = " << mc() << " in [" << ci[0] << ", " << ci[1] << "]" << std::endl;

// IV. American put (early exercise)
AmericanPutOption amPut(T, K);
CRRPricer crrAm(&amPut, 150, S0, r, sigma);
std::cout << "American put = " << crrAm() << std::endl;
```

---

## 📐 Mathematical Background

### Black-Scholes

$$C = S_0 N(d_1) - K e^{-rT} N(d_2), \qquad P = K e^{-rT} N(-d_2) - S_0 N(-d_1)$$

$$d_1 = \frac{\ln(S_0/K) + (r + \sigma^2/2)\,T}{\sigma\sqrt{T}}, \qquad d_2 = d_1 - \sigma\sqrt{T}$$

Delta: $\Delta_{call} = N(d_1)$, $\Delta_{put} = N(d_1) - 1$.

### Cox-Ross-Rubinstein

At each step the asset goes up by $(1+U)$ or down by $(1+D)$, with risk-neutral probability:

$$q = \frac{R - D}{U - D}$$

Option values are computed backward through the tree:

$$H(n, i) = \frac{q\,H(n+1, i+1) + (1-q)\,H(n+1, i)}{1 + R}$$

For American options, at each node:

$$H(n, i) = \max\big(\text{continuation value},\ \text{intrinsic value}\big)$$

### Monte Carlo

Under the risk-neutral measure the asset follows a geometric Brownian motion:

$$S_{t_{k+1}} = S_{t_k} \exp\left(\left(r - \tfrac{\sigma^2}{2}\right)(t_{k+1} - t_k) + \sigma\sqrt{t_{k+1} - t_k}\,Z_k\right), \quad Z_k \sim \mathcal{N}(0,1)$$

The price is the discounted mean of the payoffs, with a 95% confidence interval:

$$\hat{P} \pm 1.96\,\frac{\hat{\sigma}}{\sqrt{n}}$$

---

## 📊 Results

Parameters used in `main.cpp`: $S_0 = 95$, $K = 100$, $T = 0.5$, $r = 2\%$, $\sigma = 20\%$, $N = 150$ steps.

| Option | Black-Scholes | BS Delta | CRR (N = 150) | Monte Carlo (95% CI) |
|---|:---:|:---:|:---:|:---:|
| European Call | 3.6968 | 0.4124 | 3.6994 | ≈ 3.699 [3.692 ; 3.706] |
| European Put | 7.7017 | −0.5876 | 7.7043 | ≈ 7.690 [7.682 ; 7.699] |
| Digital Call | 0.3548 | 0.0275 | 0.3382 | ≈ 0.3552 [0.3547 ; 0.3556] |
| Digital Put | 0.6352 | −0.0275 | 0.6518 | ≈ 0.6349 [0.6344 ; 0.6353] |
| Asian Call (5 fixings) | — | — | — | ≈ 1.852 [1.848 ; 1.856] |
| Asian Put (5 fixings) | — | — | — | ≈ 6.235 [6.229 ; 6.241] |
| American Call | — | — | 3.7038 | — |
| American Put | — | — | 7.8487 | — |

**Observations**

- **CRR converges to Black-Scholes**: with 150 steps, vanilla prices differ by less than 0.003.
- **Digital options converge more slowly** in the tree (≈ 0.017 gap): their discontinuous payoff makes the CRR price oscillate with N.
- **Put-call parity** holds: $C - P = S_0 - K e^{-rT} = -4.005$.
- **Digital call + digital put** $= e^{-rT} = 0.9900$ (risk-free zero-coupon).
- **American call = European call** (3.7038 in both cases with the Test 3 tree): without dividends, early exercise of a call is never optimal.
- **American put > European put** (7.8487 vs 7.7088 with the same tree): the early exercise premium is ≈ 0.14.
- **Asian options are cheaper** than their European counterparts because averaging reduces volatility.
- Monte Carlo prices vary slightly from one run to another (random simulation); every Black-Scholes price lies inside its confidence interval.

> Test 1 uses $U = e^{\sigma\sqrt{h}} - 1$, $D = e^{-\sigma\sqrt{h}} - 1$; Test 3 uses $U, D = e^{(r + \sigma^2/2)h \pm \sigma\sqrt{h}} - 1$, with $h = T/N$.
---

## 🛠️ Technologies & Concepts

**Development Environment**

- C++
- Microsoft Visual Studio 2022
- Git & GitHub

**Programming Concepts**

- Object-Oriented Programming (OOP)
- Inheritance & Polymorphism
- Abstract Classes & Virtual Functions
- Operator Overloading
- Templates & STL
- Singleton pattern
- Exception handling

**Financial Models**

- Black-Scholes Model
- Cox-Ross-Rubinstein Binomial Model
- Monte Carlo Simulation
- Risk-Neutral Valuation
- Random Number Generation (Mersenne Twister)

---

## 👥 Team Members

| Name | Institution | Major | Contribution |
|---|---|---|---|
| **Thibault Michel** | ESILV | Financial Engineering | … |
| **Yanis Messas** | ESILV | Financial Engineering | … |
| **Nassim Slaouti** | ESILV | Financial Engineering | … |
| **Khelil Mehiri** | ESILV | Financial Engineering | … |
| **Maël Tremblay** | ESILV | Financial Engineering | … |

---

## 📚 References

- J. C. Hull, *Options, Futures, and Other Derivatives*, Pearson.
- F. Black & M. Scholes (1973), *The Pricing of Options and Corporate Liabilities*, Journal of Political Economy.
- J. C. Cox, S. A. Ross & M. Rubinstein (1979), *Option Pricing: A Simplified Approach*, Journal of Financial Economics.
- M. Matsumoto & T. Nishimura (1998), *Mersenne Twister: A 623-dimensionally equidistributed uniform pseudo-random number generator*.
- ESILV — *C++ for Finance* course materials.

---

<div align="center">

**ESILV — Financial Engineering · Academic Year 2026–2027**

*Developed as part of the C++ for Finance course.*

</div>
