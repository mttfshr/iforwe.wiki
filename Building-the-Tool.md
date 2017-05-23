# Overview

The tool is a UX layer that connects a graph database. The database stores information on several kinds of objects, including: People (roles: User, Artist, GroupManager, Admin), ArtistGroups, Locations, Timelines, Artworks, et al

Unauthenticated users can use the tool to interactively visualize and explore the data, which includes profiles, timelines, relationships and taxonometric visualizations.

Authenticated users and add objects and relationships. Managers and Admins can edit and delete objects and relationships.

Minimum case: it's a website. Best case: It's either a PWA/SPA or a native app.

# Architecture concepts

I have a UML draft file. Since I made that I've been working toward a Neo4j model -- need to upload a data model exported from Neo4j db

Current stack:
- Neo4j : graph database
- npm : package manager
- ejs : templating
- express : web framework

npm packages to add:
- ? : authentication and user roles/permissions
- ? : facebook graph access
- ? : touch/drag and drop form edits and submissions (for more interesting UX possibilities)

Planned stack modifications:
- D3 : visualizations
- Vue maybe : replace express, facilitate SPA 
- Laravel maybe : replace ejs

# Data schema
Neo4j is a graph database, and is structured via nodes and relationships (also think of these as vertices and edges). Both nodes and relationships can have properties. Nodes can also have one or more labels (roles).

## Current schema:
### Nodes

Properties (if in **bold** app will attemp to get prop from Facebook profile)

## Person (labels: User, Artist, GroupRepresentative)

| Property | Type | Description |
| --- | --- | --- |
| ID | int |   |
| username | str |   |
| **Name** | str |   |
| **Email** | str |   |
| **Current location** | str |   |
| **Gender** | str |   |
| **Birthday** | str |   |
| **Token** | str | if Facebook auth  |
| Authentication method | str | Whether Facebook via passport or local via email  |
| verified | bool |   |
| anonymized | bool |   |
| description | HTML | Includes bio, media, images, links to press, et al  |


## Group

| Property | Type | Description |
| --- | --- | --- |
| ID | int |   |
| Name | str |   |
| Type | list |   |
| Start date | str |   |
| Raison d'etre | More TK  | 
| verified | bool |   |
| description | HTML | Includes bio, media, images, links to press, et al  |


## Project (i.e., artwork)

| Property | Type | Description |
| --- | --- | --- |
| ID | int |   |
| Name | str |   |
| Type | list |   |
| Genre | list  | 
| verified | bool |   |
| description | HTML | Includes bio, media, images, links to press, et al  |

## Venue

| Property | Type | Description |
| --- | --- | --- |
| ID | int |   |
| Name | str |   |
| Type | list |   |
| Address | object  | 
| verified | bool |   |
| description | HTML | Includes bio, media, images, links to press, et al  |

## Timeline

TK 
Timeline is a collection of venues and dates -- not sure yet how that will get built

## Node relationships

| Node | relationship | Node |
| --- | --- | --- |
| Artist | :MEMBER_OF |  Group | 
| Artist | :FOUNDER_OF |  Group |  
| Artist | :ALIAS_OF |  Group | 
| Artist | :HAS_TIMELINE |  Timeline | 
| GroupRep | :EDITOR_OF |  Group {role: rep} | 
| Group | :ALIAS_OF |  Group | 
| Group | :PARENT_OF |  Group | 
| Group | :CHILD_OF |  Group |   
| Group | :SIBLING_OF |  Group | 
| Group | :MODELED_AFTER |  Group |  
| Group | :PRODUCED |  Project | 
| Group | :STUDIO_AT |  Venue | 
| Group | :HAS_TIMELINE |  Timeline | 
| Project | :PRODUCED_BY |  Group | 
| Project | :PRODUCED_AT |  Venue | 
| Project | :PRESENTED_AT |  Venue {date: date} | 
| Project | :HAS_TIMELINE |  Timeline |

# UX concepts

User stories

Facebook integration

# Milestones

Planning to track all milestones and progress using github issues
- need to set that up
