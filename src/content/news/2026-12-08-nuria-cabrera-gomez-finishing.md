---
id: nuria-cabrera-gomez-finishing
title: Reflections on my 3-month secondment in the Computational Metabolomics group.
date: 2026-12-08
authors: ["Nuria Cabrera Gomez"]
summary: Nuria, visiting PhD student from Cádiz, shares her experience in the group.
cover: /images/general/news.jpg
tags: ["people"]
---

My name is Nuria. I am a biotechnologist and a PhD candidate in the Department of Organic Chemistry at the **University of Cádiz, Spain**. For three months, I had the opportunity to carry out a research stay in the **Computational Metabolomics group at Wageningen University**, led by Justin, who coordinates everything and keeps all the pieces moving.

I arrived with a clear research question and a lot of mass spectrometry data. My goal was to find a way to turn months of rather "blind" isolation of *Botrytis cinerea* metabolites into a **short, prioritised list of compounds worth isolating**. The dataset consisted of LC-TIMS-MS/MS measurements from several experiments involving different fungal strains and experimental conditions.

### From mass spectrometry data to meaningful answers

What I did not fully appreciate before arriving was how much of the work happens between the instrument and the final answer.

Most of the compounds we were investigating are not represented in existing spectral libraries, and fungal metabolites are particularly poorly covered. As a result, automatic annotation tools often suggested compounds that made little biological sense for a fungus.

What proved most useful was **building our own reference list, matching compounds based on their mass, and carefully checking the available evidence, level by level**. This process helped us move beyond automated annotations and make more informed decisions about which compounds deserved further investigation.

Along the way, I had the opportunity to work with several tools developed within the group and, perhaps even more importantly, to discuss their capabilities and limitations directly with the people who develop them.

### Exploring the data with computational metabolomics tools

Three tools were particularly valuable during my research stay:

- **MS2LDA** helped me identify groups of spectra sharing common fragments and neutral losses, without requiring prior knowledge of the compounds. This provided an independent perspective on the dataset that did not rely on our existing annotations.

- **SpecReBoot** brings the concept of bootstrapping to molecular networking, helping assess how reliable individual connections are. This allowed us to distinguish more robust links in our networks from those that should be interpreted with caution.

- **arteMIS** takes a different approach by optimising molecular networking parameters. Instead of relying on default settings, it tests multiple parameter combinations and ranks the resulting networks. This helps identify molecular families without ending up with either an overly tangled network or one fragmented into isolated nodes.

Working with these tools gave me a better understanding of how computational approaches can support experimental research and, more importantly, how to critically interpret their results.

### More than just tools: the people behind the science

What impressed me most about the group is that **they do not stop at developing useful tools: they continuously improve existing ones and develop new approaches, always keeping the needs and questions of researchers in mind.**

For someone with my background, having the opportunity to work alongside people like Rosina, Joelle, Joana, Esteban and Jonas, who are constantly developing tools to make life easier for researchers like me, really changes the way you look at a dataset.

Larissa brought something particularly valuable to my experience: **the connection to laboratory experimentation**. Among all the programmes, tools, mass spectrometry data and bioinformatics approaches, she provided a much-needed link back to the experimental side of research.

I also really appreciated the interactions with the other PhD students, such as Robert. Exchanging ideas with people at a similar stage in their scientific careers, who understand the challenges and perspectives of being a PhD student, was extremely valuable. These conversations are not always easy to find elsewhere.

### Taking something home

Looking back, these three months have been much more than an opportunity to work with new computational tools. They have allowed me to approach my data from a different perspective, learn how to critically evaluate computational results, and interact with researchers who are developing the methods that make this kind of work possible.

**I leave with a documented workflow that the group can rerun without me**, but also with new skills, ideas and a much broader perspective on how computational metabolomics can support experimental research.

Finally, I would like to thank **Justin** for welcoming me into the group and coordinating everything throughout my stay. I am also grateful to everyone who made these three months such a valuable and enjoyable experience.

Thank you all!
