<p align="center">

<strong><h1>SAP Logistics Management - Warehousing</h1></strong>

<strong><h2>~~~ Software Requirements Specification ~~~</h2></strong>

<strong><h2> REPLACE: Development Topic </h2></strong>

</p>

Information Classification: SAP Internal

**Table of Contents**

- [1. Document Status](#1-document-status)
- [2. General Information](#2-general-information)
  - [2.1 Stakeholders and Roles](#21-stakeholders-and-roles)
  - [2.2 References and Preceding Documents](#22-references-and-preceding-documents)
  - [2.3 Miscellaneous / Disclaimer / Context Information](#23-miscellaneous--disclaimer--context-information)
- [3. Business Context and Scope](#3-business-context-and-scope)
  - [3.1 Business Context](#31-business-context)
  - [3.2 Viable Scope](#32-viable-scope)
  - [3.3 Extended Scope](#33-extended-scope)
  - [3.4 Out-of-Scope / Future Scope](#34-out-of-scope--future-scope)
- [4. Glossary and Terms](#4-glossary-and-terms)
- [5. Personas / Roles](#5-personas--roles)
- [6. User Stories and Detailed Requirements](#6-user-stories-and-detailed-requirements)
- [7. Non-Functional Requirements / Product Standards](#7-non-functional-requirements--product-standards)

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> _**How to use this template**_ <br />
> _The purpose of a specification document is_ <br />
>
> 1. _specify the requirements for the target group,_ <br />
> 2. _enable review of the key requirements,_ <br />
> 3. _support alignment between stakeholders,_ <br />
> 4. _also consider non-functional requirements where necessary._ <br />
>
> _Consider these guidelines when using this template:_ <br />
>
> - _Document only what is needed by reviewers and required for development of high quality software_ <br />
> - _Less is better! Write short / concise and so that it is easy to understand. Focus on key requirements, not completeness (large documents are a waste and no one will read them!)_ <br />
> - _Write for ease of understanding but don't waste time on unnecessary polishing._ <br />
> - _A template is a template and not a form. Only fill what is needed and relevant._ <br />
> <br />
>
> _Remove all instructions when the respective (sub)chapter has been edited._<br />
> <br />
> _For the review guideline, see [Document Guideline - Document Creation & Review Process](https://github.tools.sap/ngl/guidelines/blob/main/document-guidelines/guideline-document-creation-review-process.md)_. <br />
> <br />

</details>

## 1. Document Status

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> Maintain the version history of the document. The link to the version with which the PR review was started should always be linked to the version. Normally the first version should be the _For Review_ version and after the PR Review an _After Review_ version incl. link should be added. Details can be found in the [Document Guideline - Document Creation & Review Process](https://github.tools.sap/ngl/guidelines/blob/main/document-guidelines/guideline-document-creation-review-process.md). <br />
> The _Remark_ column should also contain a summary of the changes that have been made in the version.
</details>

| Version | Date | Author | Remarks |
| ------ | --- | ----- | ------ |
| draft | date | forename surname (I/D number) | ... |

## 2. General Information

### 2.1 Stakeholders and Roles

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> List all people who were involved in the creation of this document and who should be involved in the final review and sign off of this document. If you are not sure, discuss this with your PM(s) and architect and the colleagues involved. <br />

</details>

| Role | Name |
| --- | --- |
| Author(s) | forename surname (I/D number) |
| Architect | |
| Product Owner | |
| Product Manager | |
| UX Advocate | |
| UA Developer | |
| Quality Responsible | |
| Support Representative | |
| _other relevant roles_ | |

### 2.2 References and Preceding Documents

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> In this table give a list of all documents that are input to the specification document. <br />

</details>

| Document Type | Document Title + Version | Link |
| ---------- | ------------------ | --- |
| Sirius Project | _Name_ | _Link_ |
| Architecture Design Document(s) | _Name_ | _Link_ |
| Requirements Specification | _Name_ | _Link_ |
| Glossary | _Name_ | _Link_ |
| Design Project | _Name_ | _Link_ |
| UI / UX Design Specification | _Name_ | _Link_ |
| Backlog | _Name_ | _Link_ |
| SAP Patents based on this work | _Name_ | _Link_ |
| ... | | |

### 2.3 Miscellaneous / Disclaimer / Context Information

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> List here everything that is important to understand the document - be it wording or clear scope delimitation for unambiguous expectation management. <br />

</details>

## 3. Business Context and Scope

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> Give a brief overview of the document / scope, i.e. of the rest of the document. A reader / reviewer should be able to decide from this overview if they need to read the rest. <br />
> <br />
> Specify the business context of the scope of this document. What is the background to the requirements? What are the underlying business processes? What specific customer or other requirements result in the scope described in this document? Use pictures or graphics if they are conducive to understanding the overall picture. <br />
> <br />

</details>

### 3.1 Business Context

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> Provide an overview of the overall business process(es) that are enabled or improved by the requirements described in the document. Reference to related/previous developments, if available. Use pictures or graphics if they are conducive to understanding the overall picture.
> <br />

</details>

### 3.2 Viable Scope

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> Provide an overview of the viable scope, i.e. make clear what the minimum is to realize the targeted business process(es).
> <br />

</details>

### 3.3 Extended Scope

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> Provide an overview of the extended scope, i.e. describe any requirements that are not mandatory for the initial realization of the targeted business process(es) but would be useful additions that should be implemented if capacity allows.
> <br />

</details>

### 3.4 Out-of-Scope / Future Scope

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> Clarify what is out-of-scope or could be part of future versions. This helps readers to clearly define the intended scope.
> <br />

</details>

## 4. Glossary and Terms

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> In case you introduce new terms or terms unknown to an average SAP reader, use this chapter to list and explain them in a short and concise way. <br />
> In the best case, the terms should all be found in our central glossary.

</details>

| Term | Abbreviation | Definition |
| ---- | --------- | -------- |
| _tbd_ | _tbd_ | _tbd_ |

All terms that are introduced or used in connection with the scope described in this document can be found with a short definition in the [glossary](https://sap.sharepoint.com/teams/ERPDSCLogistics/Lists/Glossary/AllItems.aspx).

## 5. Personas / Roles

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> List the personas that are affected by the scope described in this document, i.e. are involved in the associated business processes. Refer to the roles defined for SAP Logistics Management, see [Personas page](personas.md).

</details>

## 6. User Stories and Detailed Requirements

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> The document is only intended to provide an overview of the underlying business processes and the scope. The detailed requirements should only be maintained in our [central Jira](https://jira.tools.sap/secure/StructureBoard.jspa?s=16242#). <br />
> This chapter shall provide an overview of the associated requirements and thus shall also serve as a starting point and navigation aid to the related requirements. Therefore, all important links to the corresponding Jira items should be listed here, such as to the corresponding portfolio epics, business process, themes and requirements. Make sure that it is clear where the specific user stories, including details, can be found.

</details>

## 7. Non-Functional Requirements / Product Standards

<details> <!-- TODO: Remove me -->
<summary>Original instruction</summary>

> The details of the non-functional requirements can also be found in Jira and important aspects for associated business requirements should also be part of the corresponding Jira requirements. <br />
> In this chapter, input can be collected for non-functional requirements related to the business processes / scope described in this document, for example information on performance KPIs or special aspects for operations or similar.

</details>

Analogous to the user stories, the non-functional requirement can be found in Jira. The corresponding theme is [Non-Functional Requirements & Product Standards](https://jira.tools.sap/browse/CLEDSCLOBNGL-18). The non-functional requirements and product standards that are particularly relevant to the business requirements described in this document are noted in the respective Jira requirements for the business requirements, see previous chapter.
