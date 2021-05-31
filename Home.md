# Specification for Open Ubiquitous Language

Author - Pavan Kumar Kunchapu

## Introduction

In the living world, any language&#39;s purpose is to **communicate**. In the computer world, any programming language&#39;s purpose is to **compute**. The sole purpose of language is to **express** the feelings or thoughts in systematically crafted language design.

Perhaps, It&#39;s time for computer languages to meet their English counterparts like how humans are using it. The reason being, today engineers are spending an enormous amount of time to learn, master various languages, SDKs and frameworks. By the time they master one language, there will be a new set of languages ready to challenge them to learn and adapt. If we closely introspect, are these efforts really worthy? Aren&#39;t we reinventing the wheel in the form of a new language/SDK?. On the other side, the businesses have to implement their business requirements in all these languages to reach their user base. It would cost their pockets huge.

What if there is a solution to fix these laborious efforts to cut short repeated learnings and implementations?. For example, a solution which is a motive behind Java Virtual Machine or a solution which is behind the World Wide Web invention. JVM has solved the problem of writing code per operating system by defining a specification with the moto Write Once, Run Anywhere. Similarly Hypertext Transfer Protocol serves as the backbone to exchange information over Web.

On the same lines, languages do need something similar sort of solution which would avoid writing implementations in each language by defining a specification. An Open Ubiquitous Language (open UL) Specification / Specification for Open Open Ubiquitous Language (SOUL), addresses this problem with a moto **Write Once, Interpret Anywhere**. It enables programmers Write for Open Ubiquitous Language Specification rather than langauge&#39;s implementation. In other words, SOUL encourages programmers to write concept driven code rather than language specific concept implementations. It expects the languages to support Open UL just like open GL / open CV / HTTP implementations.

As one of the consequences, SOUL would help programmers to quickly learn and master the other languages apart from what they are aware of. This would be a great game changer for businesses to find polyglot professionals. Hypothetically, the only thing left over in each openUL supported programming language is to learn the syntax and semantics of that particular language or if not, that must be the leftover thing.

In future sections let&#39;s examine how this can be achieved.

## Language Pyramid

Let&#39;s examine the typical computer language pyramid to sense roughly what a computer language consists of.

1. At core a language consists of

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. Syntax

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. Semantics

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c. Data types

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;d. paradigm specific - OOP / FP

2. Then language supports the generic concepts - data structures, locale, date, calendar, concurrency, memory management
3. Then language powered with rich set of feature Apis - bluetooth, camera, location etc

<p align="center">
  <img width="670" height="524" src="https://user-images.githubusercontent.com/3917434/120145675-8cec8a00-c201-11eb-92cf-bb5bf302427c.png">
</p>

If we examine the above figure from bottom up, the pyramid contains,

### Language Definition Layer

The language definition typically contains the grammar, the syntax and semantics of the language, fundamental data types and language paradigm specific support.

### Language Agnostic Layer

Typically in each language, these language agnostic concepts are defined for example data structures, date-time api, locale api, memory management, concurrency apis, http, json, open CV implementations etc.

### Language Specific Layer

Language specific concepts contains typically hardware access specific APIs like camera, location, concurrency specific like Actors, Async-Await, security specific like Permission model, to avoid boilerplate like data classes, annotations and to cohesively support reactive programming using Lambdas etc.

## Language Stack With OpenUL

The bottomline from the language pyramid is, the technology agnostic / language agnostic sense is more at the bottom and reduces if we traverse towards the top of the pyramid. Open UL would be more interested in standardising data types, language agnostic and language specific concept apis access by defining respective contracts.

The Open UL considers this agnostic sense to come up with a specification like below.

<p align="center">
  <img width="661" height="541" src="https://user-images.githubusercontent.com/3917434/120146593-f325dc80-c202-11eb-9045-10d8b32e2bd5.png">
</p>

### Api / Feature / Concept Specification

Open UL covers the length and breadth of a ubiquitous language features, starting with data types, language agnostic feature api contracts and certain category specific ex : device specific, boilerplate specific api contracts.

### Guidelines

The specification follows a certain guidelines to standardise the feature / concept&#39;s API contract.

- Use Request For Comments (RFCs) for the feature api specification.
- A typical RFC life cycle applicable to standardise the specification. Ref : [RFC life cycle from IETF](https://www.ietf.org/slides/slides-edu-document-lifecycle-02.pdf).
- The OpenUL RFCs follows **soul.rfc.xxxx** format. Let&#39;s say string api is 16th approved submission then soul.rfc.0016 refers to string api.

- Write the feature / concept api contract in the default language.
- Write the feature / concept api contract&#39;s implementation in the default language.
- Write the feature / concept api contract at least in one target language. [Refer transpilers/compilers section to automate this](#_fqyarwdueefa).
- Write the feature / concept api contract&#39;s implementation in one target language.
- Submit a sample application in the default and other supported target languages.
- Submissions from non default languages are absolutely fine, [Refer transpilers/compilers to make this available on default language](#_fqyarwdueefa).

### Default Language

The library chose Java as its default concept definition and implementation language with the top two primary reasons.

- The Java is one of the top 3 practiced and massively spread languages in the software industry.
- There are good tools which can convert Java code to other languages for ex : Java to C++, Java to Objective C, Java to C# etc. [Refer transpilers/compilers section to know their influence](#_fqyarwdueefa).

On a different note, The original Java authors have thought through many platform specification challenges and their Apis nicely abstracted, for ex : java.lang.String implementation. The programmers can be inspired by these Apis to publish specifications.

### Implementation

There are two types of implementations to be noted.

1. The api specification presence in OpenUL supported language. Which will be happening using transpilers/compilers.
2. The api specification specific implementation in OpenUL supported languages.

A typical language with OpenUL implementation would be depicted like below

<p align="center">
  <img width="801" height="581" src="https://user-images.githubusercontent.com/3917434/120146732-2c5e4c80-c203-11eb-9984-51c562cd71c4.png">
</p>

## Transpilers and Compilers

To avoid writing code in each openUL supported language, developing smart transpilers which convert application code from one openUL supported language to other openUL supported language is the key. The prerequisite is the code has been written using openUL specification.

#### How to write a transpiler?

- Tools like [ANTLR](https://www.antlr.org/) come handy here to write transpilers.
- Make sure the source language has an Abstract Syntax Tree library.
- Write An AST Adapter from the source language to target language. For ex Let&#39;s say we wanna write Java2C# transpiler then, the Java2C#ASTAdapter, would be taking Java AST as input and emitting C# AST then after compilation it will be emitting the C# code.

#### How to write a compiler?

- This link serves as a nice reference - [https://modeling-languages.com/building-languages-kotlin/](https://modeling-languages.com/building-languages-kotlin/)
- The steps shared in writing transpiler still applicable here as well.

The code transpiration / compilation can be depicted like below

<p align="center">
  <img src="https://user-images.githubusercontent.com/3917434/120147042-ac84b200-c203-11eb-9789-6a164991f633.png">
</p>

## Technology Agnostic Development (TagD)

SOUL directly enables the possibility of Technology agnostic development, which will reduce the overall cost involved in supporting multiple languages for an enterprise business application.

Let&#39;s assume an enterprise application is having multiple technologies as part of its solution something like below

<p align="center">
  <img width="801" height="581" src="https://user-images.githubusercontent.com/3917434/120147471-5401e480-c204-11eb-8b21-31f0bd0d8ed2.png">
</p>

Then developing such a business solution where the domain logic is pretty much the same on each client would be very cost incurring, time taking, demands technology specific engineers expertise.

If we power all these technologies to support openUL and the domain logic is written using SOUL then it can be depicted like below. Assume the source language is java for example.

<p align="center">
  <img width="891" height="471" src="https://user-images.githubusercontent.com/3917434/120147475-55cba800-c204-11eb-9466-93bb25a216b2.png">
</p>

This would reduce the overall solution implementation cost, in terms of expertise, development, time to develop.

## Contributions

The SOUL team works in conjunction with open source enthusiasts and communities to make Open UL into reality. The SOUL also encourages the engineers to come up with specifications for any common language features. For ex : A specification for String api, which can be adhered in all programming languages. Float a RFC to get it reviewed and accepted by the community engineers to make it as a standard.

## Repository

- Website - [openul.io](http://openul.io/)
- Repo - [https://github.com/pavan2you/openul](https://github.com/pavan2you/openul)