---
layout: tutorial_hands_on

title: Using the De.KCD Data Management Platform on the Cloud technical guide
description: A step-by-step overview of how to use the guide, how to navigate it, how to find a topic, and what the rest of the guide contains
slug: dm_tech_use
level: beginner
time_estimation: 30 minutes
questions:
  - How do I find my way through the guide, the Onboarding page and the decision tree?
  - Which page or section should I read for my question?
  - What does the guide contain, and what does it not contain?
objectives:
  - Understand the purpose and scope of the "Data Management Platform on the Cloud" guide.
  - Navigate the site and find a topic with the menus and the search.
  - Choose between the Onboarding page, the Navigation guide, the decision tree and the full step-by-step page.
  - Know what the other sections and pages contain, and in which order to read them.
requirements:
- Basic understanding of research data management.
- Interest in FAIR principles and cloud affinity.
key_points:
- The guide is a technical quickstart: it helps to decide on a solution and to navigate its documentation, it does not replace it.
- The Onboarding page is the short version, the Navigation guide helps to find a topic, the decision tree helps to choose, and the step-by-step page has the details.
- The step-by-step page is long, so you can use the right menu and the search instead of reading it from top to bottom.
- Several topics have their own page: backups and security, data storage, pseudonymization, assemblies, semantic graphs, LLMs and Kubernetes.
version:
    - main
life_cycle: active
contributions:
  authorship:
  - Alain Becam
  editing: AB
  funding: deKCD/BMBF
---

> <agenda-title>Table of Contents</agenda-title>
>
> In this tutorial we will deal with:
>
> 1. TOC
> {:toc}
>
{: .agenda}


# **Scope**

This tutorial is not a course on Linux, Docker or Kubernetes. It is a guided tour of the [De.KCD - Data Management Platform on the Cloud, step by step](https://abecam.github.io/DeKCD-DMOnTheCloud/) guide: what it contains and how to use it. It is mostly on the technical side of Data Management.

By *Data Management platform* we mean an online application with a data repository (a database or other), such as those listed in the [DeKCD registry of FAIR data management platforms for the Cloud](https://dekcd.github.io/FAIR-DMP-Registry/). If you do not know yet which platform you want, start with the registry (see the companion tutorial), then come back here to decide how to run it.

# **Prerequisites**

To follow this tutorial:

- Knowledge of what a Data Management Platform is,
- Knowledge of the FAIR principles.

# **Why a guide on the technical side?**

Several online resources cover the planning of Research Data Management, such as [RDMKit](https://rdmkit.elixir-europe.org/), which also links to related resources. The guide is **only focused on technical aspects**: how much effort, how complex, what security risk, what is gained. It tries to save time in three ways:

1. deciding which solution to adopt,
2. understanding enough of each solution to navigate efficiently through its documentation,
3. giving working and explained examples that can be used as they are or as a base for your own solution.

It goes from a simple local setup to a full Kubernetes-based setup, and it is aimed at research projects and institutions.

> <tip-title>Recommended approach</tip-title>
>
> A good order is to start with RDMKit for the general view of Research Data Management, then use this guide for the technical view, and finally the official documentation of the chosen tools.
{: .tip}

><hands-on-title>Step 1: Access the guide</hands-on-title>
>
> 1. Open your browser and go to [https://abecam.github.io/DeKCD-DMOnTheCloud/](https://abecam.github.io/DeKCD-DMOnTheCloud/).
> 2. Spend a few minutes exploring the page without reading it in detail: we will cover the menus next.
>
> ![Home page with the three menu areas](../../images/DMCloud_Home.png "The home page and its three menu areas"){: .responsive-img }
>
{: .hands_on}

><hands-on-title>Step 2: Find your way with the menus</hands-on-title>
>
> The site is a [Quarto](https://quarto.org/) website, and the menus are on the top, the left, and the right:
>
> - **Top menu**: *Home* (the step-by-step guide), *About*, *Privacy Policy*, and the GitHub logo linking to the source repository.
> - **Left menu**: all pages of the guide.
> - **Right menu** ("On this page"): the sections of the current page. Sub-sections are shown in the menu when you are in the parent section.
>
> ![Top menu](../../images/DMCloud_TopMenu.png "The top menu"){: .responsive-img }
>
> The left menu lists the different pages:
>
> ![Left menu](../../images/DMCloud_LeftMenu.png "The left menu"){: .responsive-img }
>
> | Page | Use it when... |
> | --- | --- |
> | Data Management Platform on the Cloud, step by step | you want the full explanation, with examples (the Home page) |
> | Onboarding | you want a short summary with links to the details |
> | Navigation guide | you are looking for a specific topic |
> | Technical Platform decision tree | you have to decide which level of solution you need |
> | Backups and Security | you are about to expose a platform or to store valuable data |
> | Data Storage | you need to decide where and how the data is stored |
> | Pseudonymization | you work with sensitive data that must be protected before sharing |
> | Building an Assembly | several applications have to work together |
> | Semantic graphs | you need to understand RDF, knowledge graphs and ontologies |
> | General Considerations for Using LLMs in Research Data Management | you consider using LLMs with your data |
> | Kubernetes - step by step | you need an introduction to Kubernetes |
>
> The right menu is the one used most of the time, as the step-by-step page is long (19 sections, many with sub-sections):
>
> ![Right menu](../../images/DMCloud_RightMenu.png "The right menu"){: .responsive-img }
>
> > <hands-on-title>Find the page about backups</hands-on-title>
> >
> > From the Home page, go to the page about backups and security.
> >
> > > <solution-title>Solution</solution-title>
> > > Click on *Backups and Security* in the left menu.
> > >
> > > ![Selecting the page in the left menu](../../images/DMCloud_LeftMenu.png "Selecting the Backups and Security page"){: .responsive-img }
> > {: .solution}
> >
> {: .hands_on}
>
{: .hands_on}

><hands-on-title>Step 3: Using the search</hands-on-title>
>
> The search, powered by Quarto, is accessed by clicking on the magnifying lens icon at the top right of the top menu. In the pop-up that appears, typing should automatically start a search. Clicking on one result leads to the paragraph containing it.
> ![Starting a search](../../images/DMCloud_SearchButton.png "Starting a search"){: .responsive-img }
> ![Doing a search](../../images/DMCloud_Search.png "Doing a search"){: .responsive-img }
>
> <details-title>Notes</details-title>
> > Depending on the size of the window, there could be 2 magnifying lenses. They both have the exact same function.
> >
> {: .details}
>
> > <hands-on-title>Find the section about Proxmox</hands-on-title>
> >
> > Using the search, look for Proxmox and find what it is used for compared to Kubernetes.
> >
> > > <solution-title>Solution</solution-title>
> > > Click on the magnifying lens and type *Proxmox*. Select the result in the step-by-step page: it leads to section *13.3 Proxmox VE — Virtualisation Without VMware*. The sub-section *13.3.2 Proxmox vs. Kubernetes — when to use which* explains that Proxmox virtualises hardware (virtual machines and Linux containers) while Kubernetes orchestrates application containers: they work at different layers and can be combined.
> > >
> > > ![Search result](../../images/DMCloud_SearchResult.png "The section about Proxmox"){: .responsive-img }
> > {: .solution}
> >
> {: .hands_on}
>
{: .hands_on}

><hands-on-title>Step 4: Choose your entry point</hands-on-title>
>
> There are four ways to start, depending on your time and your question.
>
> - **Onboarding**: the condensed version of the guide. Each section points to the matching part of the full guide.
> - **Navigation guide**: a short overview to find a specific topic.
> - **Decision tree**: a more detailed way to answer "when to go full cloud, or with a containerised solution?".
> - **Step-by-step guide** (Home): all the details. Each section assumes that you know the previous ones, so if you already know one, jump to the next.
>
> ![The Onboarding page](../../images/DMCloud_Onboarding.png "The Onboarding page"){: .responsive-img }
>
> ![The Navigation guide](../../images/DMCloud_NavigationGuide.png "The Navigation guide page"){: .responsive-img }
>
> ![The decision tree](../../images/DMCloud_DecisionTree.png "The decision tree page"){: .responsive-img }
>
> > <hands-on-title>Choose the right level</hands-on-title>
> >
> > You are a PhD student with a small analysis tool. You are the only user, nobody else needs to access the data, and you want to try the tool. Which level of solution is described as sufficient, and what is its limitation?
> >
> > > <solution-title>Solution</solution-title>
> > > In section *5 When to…*, a very simple use case with a single application and a single user, without data sharing, can be handled with a local installation on a personal computer ("bare metal"). It is the simplest solution but the least scalable and the least secure: it is not recommended for production but useful for testing and development.
> > {: .solution}
> >
> {: .hands_on}
>
{: .hands_on}

## Step 5: Discover what else is in the guide

The step-by-step page follows a logical order: orient yourself, decide, learn the foundations, build, then look at alternatives and cross-cutting topics. This step presents each group and how to use it.

> <tip-title>A quick overview of the complexity</tip-title>
>
> The sections starting with a *Recommended learning path* box tell you how difficult the topic is and which external resources to use. Read these boxes first to decide if you need the section.
{: .tip}

![A recommended learning path box](../../images/DMCloud_LearningPath.png "A Recommended learning path box"){: .responsive-img }

### Orientation (sections 1 to 4)

These short sections give the goals and scope, point to the Onboarding and Navigation pages, explain how the guide relates to RDMKit, and say how to use the guide (each section assumes you know the previous ones).

**How to use it:** read them once, in two minutes. Section 3 is useful if you are new to Research Data Management: RDMKit covers most non-technical aspects that are outside the scope of the guide.

### Decide (sections 5 and 6)

- **5 When to…**: a simplified answer to "which level of solution?": local installation, virtual machine, containers, container orchestration. It also has a Note on hosted services (De.NBI Cloud, European Open Science Cloud, EGI, Gaia-X, ACCESS, Digital Research Alliance of Canada, Nectar Research Cloud, GWDG Academic Cloud...) and a Tip about existing Data Management solutions such as Seek instances.
- **6 Common remarks**: principles that apply to every solution: keeping the difficulty under control, choosing the level of service, planning for future problems and not future functionalities, documenting all specific changes, and using version control.

**How to use it:** read these two sections before anything else, then use the decision tree page for a more detailed answer. If your institution offers a hosted service, check it first.

### Foundations (sections 7 to 9)

- **7 Quick introduction to Linux/Unix**: a checklist of what to know: essential commands, important folders, users and groups, cgroups (what makes containers possible), text browsers to check a web page from a shell, firewall, SSH and VPN, exporting a display with X11, remote desktop, and the main web servers.
- **8 Bare-Metal setup and Virtual Machines**: the vocabulary (bare metal, emulation, virtualization).
- **9 Containers, Overview of Docker usage**: the vocabulary (image, container, volume, Docker Compose), a minimal mental model, and useful things to know such as the entrypoint and the cmd of an image.

**How to use it:** treat them as a checklist. If a word is unknown, read the corresponding sub-section; otherwise skip to the next section. The learning-path boxes tell you if you need a book or if online tutorials are enough.

### Build (sections 10 to 12)

- **10 Moving to Docker compose**: advantages, things to take into account, a typical `docker-compose` file explained step by step (with environment variables, YAML anchors and a health check), typical usage, env files, namespaces and their collisions, container names and bind mounts.
- **11 How to build a Dockerfile**: why the guide recommends writing a Docker compose file but not a Dockerfile for an application you do not develop, testing/development versus production, and when containerization is not possible.
- **12 From Docker compose to Kubernetes**: why and when to move to Kubernetes, with a quick overview of its concepts (pods, nodes, declarative manifests) and a link to the Kubernetes page.

**How to use it:** if a platform already provides a Docker image, sections 9 and 10 are usually enough to start. Section 10 can be used as a model for your own compose file. Come back to sections 11 and 12 only if you need to build an image or to scale.

### Alternatives (section 13)

Section 13 presents the other solutions, each with what it offers, what it costs and where to find its documentation:

- 13.1 and 13.2: Linux packaging / bare-metal setup, and how to decide between virtualizing and containerizing an application,
- 13.3: Proxmox VE, with a comparison table with Kubernetes,
- 13.4: OpenStack, including Ceph and Magnum (Kubernetes as a service),
- 13.5: lightweight and cloud-native orchestrators (Nomad, Docker Swarm, Amazon ECS, Google Kubernetes Engine, serverless containers, Google Cloud Run) and a comparison table,
- 13.6: Apache Software Foundation solutions (HTTP Server, Tomcat, Kafka, Spark, Airflow, Solr).

**How to use it:** do not read it all. Use the search or the right menu to go to the solution you are considering, and use the comparison tables to eliminate the options that do not fit.

> The solutions of the big cloud providers are generally billed per use, so the cost can grow quickly. The guide has a Warning about it in section 13.5.3.
{: .warning}

### Cross-cutting topics (sections 14 to 19)

- **14 Scalability**: vertical and horizontal scalability, and why it depends on the platform.
- **15 Databases**: why a basic knowledge of the database used by the platform is useful, with pointers to learn SQL.
- **16 Security**: the basic principles to apply, with details in the *Backups and Security* page.
- **17 Going to an assembly**: connecting several applications (see also the *Building an Assembly* page).
- **18 Automatize the setup**: Puppet, Ansible and Terraform, and CI/CD and GitOps with a minimal GitHub Actions example.
- **19 Many choices: tools, solutions and platforms**: a closing overview of the available choices.

**How to use it:** these sections apply whatever the level you choose. Read them when you have a first idea of your solution, and always read the security part before exposing a platform.

### The separate pages

| Page | What it contains | Read it... |
| --- | --- | --- |
| Backups and Security | the main risks and the backup strategies | before exposing a platform or storing valuable data |
| Data Storage | how the data can be stored, including object storage | when choosing where the data lives |
| Pseudonymization | protecting sensitive data before sharing it | when personal data is involved |
| Building an Assembly | making several applications work together | when one platform is not enough |
| Semantic graphs | RDF, serialization formats, database comparison, OWL | when your data is a knowledge graph |
| LLMs in Research Data Management | general considerations for scientists | before using LLMs with research data |
| Kubernetes - step by step | an introduction to Kubernetes, with free learning resources | before deciding to use Kubernetes |

### A suggested way to read, depending on your goal

| Your goal | Suggested path |
| --- | --- |
| Get a quick overview | Onboarding, then the decision tree |
| Find one specific topic | Navigation guide or the search |
| Set up a platform that already has a Docker Compose file | sections 5 and 6, then 9 and 10, then *Backups and Security* |
| Compare infrastructure solutions | sections 5 and 6, then 12 and 13, then the *Kubernetes* page |
| Work with sensitive data | *Pseudonymization* and *Backups and Security* first |

## Step 6: Know the limits of the guide

The guide does **not** provide a complete documentation of each solution: it is meant to give enough information to understand a solution and to navigate its documentation. It cannot plan for what is already in place at your institution (existing servers, a virtual machine infrastructure, local IT support), which can be a strong base for your setup if it is well documented and supported. It also does not cover the non-technical aspects of Research Data Management: see RDMKit.

The guide is open source, and contributions and corrections are welcome through the [GitHub repository](https://github.com/abecam/DeKCD-DMOnTheCloud), also reachable with the GitHub logo in the top menu.

# Conclusion

You now know how to find your way on the **Data Management Platform on the Cloud** site, and what it contains. Start with the Onboarding page, the Navigation guide or the decision tree, use the right menu and the search to jump to what you need, and read the sections in the order that matches your goal: decide first, then the foundations, then build, then look at alternatives and cross-cutting topics.

For questions or contributions, contact:  
**Alain Becam** – [Alain.Becam@bioquant.uni-heidelberg.de](mailto:Alain.Becam@bioquant.uni-heidelberg.de)  
Project site: [https://datenkompetenz.cloud/](https://datenkompetenz.cloud/)
