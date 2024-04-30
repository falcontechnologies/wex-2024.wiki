# Work Experience 2024

## Introduction

This is a simple project to accomplish a task that has general applicability for many software projects. It will be used to provide some experience with general software development processes in a team. It is intended to be a simplified process, highlighting some of the common elements of a process currently in practice.

Many applications have a need to access an API or other external data source to capture information that is further used for some business purpose. Examples include currency exchange rates, mortgage rates, professional license status, census data and many geospatial uses. To simplify the context and avoid a lengthy explanation of domain specific terms, an open LEGO :tm: database is used as the sample data since many students will have had experience with the system and related concepts.

## Purpose

This project should
* provide a way to capture data files from a remote website on a schedule.
* create a PostgreSQL database with a schema to support the data files.
* provide a scheduled technique to ingest the data files into the database. Note that this might be a replacement (truncate/reload) or an incremental update/replacement. A decision document should be made discussing the choice and selected technique.
* provide a ci/cd process using github actions to deploy the different components. (time permitting)
* provide a simple interface to access the database - specifically answering the use case of getting the count and list of bricks given a set number. (time permitting)

## Prerequisites

* A github account to permit access to the repository.
* A PostgreSQL instance installed locally or a shared instance in the cloud.
* A configured development tool or set of tools to implement code and database access.

## Decisions

Several decisions are required to be made during the initial phase
* which major components are required to build this system?
* which of these components must be built?
* how is the data accessed?
* what things do we know about the data? This should include frequency of updates, quantity of change, size of data by entity and other attributes.
* what is the most applicable way to load incremental changes?
* what computer language(s) will we use and why.
* what administration is needed to ensure long term access?
* give the need for administration, what logging information is needed from the application(s)?
* what other decisions were unknown at the start?

### Related

While considering decisions made, you should also think about the following things
* why do you think this system is being built?
* how does the data impact the design?
* how can you identify risks that would impact the design, building or operation of this system?
* how can you see a user of this system interacting with it?
* as a technical person, what suggestions can you offer to the product team to improve this system. This might include things like speed to market, risk mitigation, issues related to data quality, quantity or frequency, operational success, value (think like a user)

## Development process

The development process will follow the general model of Kanban. The requirements will be reviewed, issues will be created and linked (this issue is dependant on that issue) and work will take an issue through to the completed state. As work progresses, new or modified requirements will be discovered and new issues will be created.

Each issue should be described in enough detail to provide a rough estimate of the effort needed to complete the issue. This is a difficult thing to do when issues are vague, so one issue might result in 3, 10, 100 issues being created to better describe the problem the initial issue described.

Developers should try to avoid having more than two or three issues at most in progress at any time. Generally, more important issues will be worked on first and lower priority issues will be worked on as time permits.
