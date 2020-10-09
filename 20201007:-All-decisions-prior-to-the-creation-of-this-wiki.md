# 20201007: All decisions prior to the creation of this wiki

## 20201007: Wiki created

* The team decided to create a wiki to capture deep institutional and technical knowledge for CSL projects

## 20200925: Decision to build both CSL Esports and CSL College sites through the same codebase (both FE and BE).

* Since most of the CSL Esports (formerly WGN) functionality is a subset of the CSL College (formerly CSL) functionality, we decided it would be simplest to keep CSL College code and CSL Esports code in the same codebase on both FE/BE.
* Despite the code for both sites living in the same codebases, we decided to have 2 separate sets of deployments for CSL Esports and CSL College. Data between the 2 deployments is NOT shared so, i.e., things in-common like news must be copied between the platforms by admins
  * Paul: "Treat them as 2 separate businesses"
* Using ENV variable and conditional logic to distinguish between the 2 platforms.

## 20200721: "[Division](https://github.com/cslorg/ono-sendai-cyberspace-7/wiki/Glossary#division)" is made into a formal concept

* Previously "division" was represented by a loose `division_name` field on `Season`. To enable better grouping / querying of leagues-by-division we introduced a Division model

## 2020????: WGN is re-branded as CSL Esports, CSL is rebranded as CSL College

## 2020????: CSL is bought by Access Holdings
