**Status: Work In Progress.**
Discussion and comments in [Issue 3246](https://github.com/pravega/pravega/issues/3246).


Table of Contents:
1. [Motivation](#motivation)  
2. [Requirements](#requirements)  
3. [Design](#design)  
4. [Assumptions](#assumptions)  
5. [Limitations](#limitations)  
6. [Server-Side Changes](#server-side-changes)  
7. [Client API](#client-api)  

***

# Motivation
Enable a way to add Tags to a given Stream. Tags are singleton labels that are useful specify identifying attributes of a Pravega Stream that are meaningful and relevant to users. These singleton tags do not directly imply semantics to the core Pravega system. Tags can be used to organize and select a subset of Streams under a given Scope.

This will enable the ability to tag streams with the type of content indicating whether the stream contains video, JSON, or something else for the given Scope.


# Requirements

# Design


# Assumptions


# Limitations


# Server-Side Changes
## Segment Store


## Controller

# Client API
