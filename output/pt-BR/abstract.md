# Abstract - Guia de Implementação Base da Rede Nacional de Dados em Saúde (RNDS) v1.0.0

## Abstract

### Introduction

The Base Implementation Guide for the [National Health Data Network (RNDS)](https://www.gov.br/saude/pt-br/composicao/seidigi/rnds) provides general guidance for integrating health information systems with Brazil's national health data network. It is intended for health authorities at the state, municipal, and Federal District levels, healthcare organizations, software developers, and system integrators. The guide brings together the common procedures and technical requirements for accessing RNDS services and directs implementers to the specific implementation guides for the supported health information models, which use the [HL7 FHIR R4 standard](https://hl7.org/fhir/R4/). 

### Contextualization

The RNDS is Brazil's national interoperability platform for the Unified Health System (SUS) data ecosystem, aligned with the Brazilian Digital Health Strategy. It enables the secure and standardized exchange of health information to support continuity of care, health surveillance, and healthcare management, while observing requirements for data security, privacy, and integrity.

This guide describes the integration pathway, including institutional credentialing, digital certificate requirements, authentication, access to testing and production environments, and the use of RNDS web services. It explains the general procedures for submitting, retrieving, replacing, and deleting health documents through RESTful interfaces, helping implementers understand how local systems interact with the national network.

The guide also publishes the RNDS EHR Services CapabilityStatement and a catalog of messages and errors represented as FHIR terminology artifacts. These resources support the interpretation of service capabilities and responses. The general integration guidance should be consulted together with the implementation guide for each selected information model, where the corresponding clinical content, FHIR profiles, terminology requirements, and examples are specified.

By providing a common reference for integration across the RNDS information models, this guide supports consistent implementation and the reliable exchange of health information. It helps healthcare organizations and technology providers connect their systems to the national network and supports the expansion of an interoperable digital health ecosystem in Brazil.

