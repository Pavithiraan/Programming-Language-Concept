# Background of C# and Blazor (Section B.1)

## 1. History and Motivation (Why It Was Invented)
* **C# (2000):** Created at Microsoft by a design team led by **Anders Hejlsberg** and standardized under **ECMA-334** and **ISO/IEC 23270**. C# was invented to combine the rapid application development and productivity of Visual Basic with the expressive syntax and power of C++, while eliminating manual memory management errors through automatic garbage collection, strong static type checking, and unified execution on the **.NET Common Language Runtime (CLR)**.
* **ASP.NET Core (2016) & Blazor (2018 / GA 2020):** ASP.NET Core was introduced as an open-source, cross-platform, high-performance redesign of the legacy Windows-only ASP.NET framework. Built on top of ASP.NET Core (and continuously updated through modern releases up to **.NET 11**), **Blazor** (*Browser + Razor*) was created by **Steve Sanderson** at Microsoft to enable developers to build interactive client-side and server-side web UIs directly in **C#**, eliminating the need to split web applications across separate JavaScript/TypeScript front-end and C# back-end codebases.

## 2. Language Category and Programming Styles
Referring to the language classifications in Lecture 1, C# is a **multi-paradigm** programming language supporting several complementary programming styles[cite: 10]:
* **Imperative / Procedural and Object-Oriented (Primary):** C# models computation around variables, mutable state, assignment statements, and structured loops, organized through classes, interfaces, inheritance, encapsulation, and polymorphism[cite: 10].
* **Functional Programming Support:** Modern C# supports declarative functional constructs, including first-class functions, lambda expressions, Language Integrated Query (LINQ), pattern matching, and immutable `record` types[cite: 10].
* **Generic and Asynchronous Event-Driven:** C# provides compile-time generics (e.g., `List<T>`, `RenderFragment<T>`) alongside built-in asynchronous programming (`async`/`await`) and UI event callbacks (`@onclick`) for responsive web interfaces.
* **Markup / Programming Hybrid (Razor Syntax):** Blazor `.razor` components embed C# expressions and `@code` blocks directly inside HTML markup, matching the markup/programming hybrid category in Lecture 1[cite: 9, 10].

## 3. Primary Application Domains and Real-World Samples
Lecture 1 highlights C# as a primary language in the **Business** domain—where precise decimal arithmetic, reporting, and reliable data handling are essential—as well as **Web Software**[cite: 10]:
* **Enterprise and Full-Stack Web Applications (Blazor & ASP.NET Core):** Internal business dashboards, customer portals, and data-driven SaaS platforms (e.g., **Microsoft Learn**, **Stack Overflow** backend infrastructure, and open-source Blazor component suites such as **MudBlazor** and **Radzen**).
* **Cloud-Native Microservices and REST APIs:** High-throughput backend services deployed across Microsoft Azure, AWS, and Docker containers.
* **Cross-Platform Desktop and Mobile Applications:** Enterprise Windows tools built with WPF/WinForms and cross-platform native/hybrid applications built with **.NET MAUI** (which supports hosting Blazor UI components).
* **Game Development:** Industry-standard game scripting via the **Unity** engine (used in titles such as *Hollow Knight*, *Cuphead*, and *Genshin Impact*).

## 4. Current Popularity Evidence (Two Independent Sources)

### Source 1: TIOBE Programming Community Index (Language Index)
* **Findings:** In the **November 2026 TIOBE Index**, C# ranks **#5 globally** with a **3.39%** rating—remaining in the Top 5 alongside Python, C, Java, and C++—and was named the **TIOBE Programming Language of the Year for 2025**.
* **Data Collection Method:** TIOBE calculates monthly ratings by aggregating search engine query counts across major global search engines (including Google, Bing, Wikipedia, and YouTube) for phrases containing `"<language> programming"`.
* **Potential Bias:** The index measures **search engine traffic and public mindshare** rather than active production code volume or developer headcount. It can fluctuate due to search engine ranking changes and measures C# broadly across all domains (web, enterprise, and gaming) rather than isolating Blazor specifically.

### Source 2: Stack Overflow Annual Developer Survey (Developer Survey)
* **Findings:** In the **2026 Stack Overflow Developer Survey** (over 30,000 developer respondents), **C# is actively used by 27.1% of developers** (placing in the Top 8 languages globally), while **ASP.NET Core is used by 17.3%** of respondents (placing among the Top 8 web frameworks/technologies).
* **Data Collection Method:** Data is collected annually via a global, voluntary online questionnaire completed by software developers worldwide.
* **Potential Bias:** The survey carries **self-selection and community bias**, as respondents are voluntary Stack Overflow users. This tends to over-represent English-speaking web and open-source developers while under-representing closed corporate enterprise teams where .NET and C# adoption is traditionally even higher.

### Popularity Conclusion
Both independent sources confirm that **C# and the ASP.NET Core / Blazor ecosystem maintain strong, sustained global adoption**. The TIOBE Index demonstrates consistent Top-5 industry visibility and recent Language of the Year recognition, while the Stack Overflow Developer Survey verifies widespread active production usage among web developers. Despite differing collection biases, the combined evidence confirms that C# with Blazor is a mature, actively maintained, and industry-relevant web technology.

## 5. Implementation Method (Lecture 1)
Referring to the implementation strategies in Lecture 1, C# uses a **Hybrid Implementation combined with Just-in-Time (JIT) Compilation** rather than pure interpretation[cite: 10]:
* **Step 1 — Compilation to Intermediate Code:** The C# compiler (`csc` / Roslyn) performs lexical, syntax, and semantic analysis to translate C# source code into a platform-independent bytecode called **Common Intermediate Language (CIL)**, stored inside `.dll` assemblies[cite: 10].
* **Step 2 — Virtual Machine & JIT Compilation:** At runtime, the **.NET Common Language Runtime (CLR)** acts as a virtual machine. Its **Just-in-Time (JIT) compiler** compiles each CIL method into native machine code the first time it is called and caches that native code for subsequent calls, balancing portability with fast execution[cite: 10].
* **Blazor Execution Models:**
  * *Blazor Server / Interactive Server:* Executes compiled CIL on the server's .NET CLR via JIT compilation and updates the browser DOM over a real-time SignalR connection.
  * *Blazor WebAssembly (WASM):* Runs compiled .NET assemblies directly inside the client browser on a WebAssembly-based .NET runtime, supporting both IL interpretation and Ahead-of-Time (AOT) compilation to WebAssembly.

## 6. Available Programming Environments (Lecture 1)
As outlined in Lecture 1, C# and Blazor applications are developed using full-featured Integrated Development Environments (IDEs) and command-line toolchains[cite: 10]:
* **Microsoft Visual Studio (Visual Studio .NET):** Highlighted in Lecture 1 as a comprehensive IDE for .NET web and desktop applications, featuring Razor component editing, integrated debugging, SQL database explorers, and direct cloud publishing[cite: 10].
* **Visual Studio Code (VS Code):** A lightweight, cross-platform editor (Windows, macOS, and Linux) noted in Lecture 1, extended with the official **C# Dev Kit** and Razor tooling for Blazor development[cite: 10].
* **JetBrains Rider:** A cross-platform commercial .NET IDE providing static code analysis, automated refactoring, and integrated database tools.
* **.NET Command-Line Interface (`dotnet` CLI):** A cross-platform terminal toolchain (`dotnet new blazor`, `dotnet watch`, `dotnet build`, `dotnet publish`) for lightweight workflows and automated CI/CD deployment.