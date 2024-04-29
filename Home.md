# Work Experience 2024

## Introduction

This is a simple project to accomplish a task that has general applicability for many software projects. It will be used to provide some experience with general software development processes in a team. It is intended to be a simplified process, highlighting some of the common elements of a process currently in practice.

Many applications have a need to access an API or other external data source to capture information that is further used for some business purpose. Examples include currency exchange rates, mortgage rates, professional license status, census data and many geospatial uses. To simplify the context and avoid a lengthy explanation of domain specific terms, an open LEGO(:tm:) database is used as the sample data since many students will have had experience with the system and related concepts.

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
* how is the data accesses?
* what things do we know about the data? This should include frequency of updates, quantity of change, size of data by entity and other attributes.
* what is the most applicable way to load incremental changes?
* what computer language(s) will we use and why.
* what administration is needed to ensure long term access?
* give the need for administration, what logging information is needed from the application(s)?
* what other decisions were unknown at the start?

## Development process