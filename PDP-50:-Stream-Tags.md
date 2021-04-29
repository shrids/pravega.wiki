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
Enable a way to add Tags to a given Stream. Tags are _**singleton labels**_ that are useful specify identifying attributes of a Pravega Stream that are meaningful and relevant to users. These singleton tags do not directly imply semantics to the core Pravega system. Tags can be used to organize and select a subset of Streams under a given Scope.

This will enable the ability to tag streams with the type of content indicating whether the stream contains video, JSON, or something else for the given Scope.

Example labels:
* contentType=video 
* camera=NorthWing-1
* location=pillarB3
* sensor_123

# Requirements
The requirements for this feature are listed below.

## 1. Syntax and character set
* A valid Tag or singleton label can be up to 256 Unicode characters in length.
* A Stream can be associated with upto 128 Tags.
* A valid Tag or singleton label must begin with an alphanumeric character ([a-z0-9A-Z])
* A valid tag contain dashes (-), equals(=), underscores (_), dots (.), and alphanumeric between.

## 2. Security
* Same pattern as followed by other Controller APIs
  - READ permissions for all the get APIs.
  - READ_UPDATE permissions for all the update/create APIs.

## 3. All the operation (CRUD) on Stream tags are under a given scope.


# Design


# Assumptions


# Limitations


# Server-Side Changes
## Segment Store


## Controller

# Client API
