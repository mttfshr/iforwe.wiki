# Overview

The tool is a UX layer that connects a graph database. The database stores information on several kinds of objects, including: People (roles: User, Artist, GroupManager, Admin), ArtistGroups, Locations, Timelines, Artworks, et al

Unauthenticated users can use the tool to interactively visualize and explore the data, which includes profiles, timelines, relationships and taxonometric visualizations.

Authenticated users and add objects and relationships. Managers and Admins can edit and delete objects and relationships.

Minimum case: it's a website. Best case: It's either a PWA/SPA or a native app.

# Architecture concepts

Current stack:

Neo4j : graph database

Nuxt : application framework in Vue.js ecosystem, so that includes:
- Vue.js : client side view renders and templating
- Node.js : server side 
- Express : web framework
- express-session : to talk to neo4j driver over bolt protocol

Auth0 : auth and roles, which is a service using JWT (Auth0 is handling Facebook login) 

still to add:
- Bueify (?) : components and UI library
- hammer.js : touch/drag and drop form edits and submissions (for more interesting UX possibilities)
- Alchemy.js and/or D3.js: graph presentation

# Data schema
Neo4j is a graph database, and is structured via nodes and relationships (also think of these as vertices and edges). Both nodes and relationships can have properties. Nodes can also have one or more labels (roles).

## Current schema:

You can check out the interactive browser here: [http://hobby-jchojlaijildgbkedoidgipl.dbs.graphenedb.com:24789/browser/](http://hobby-jchojlaijildgbkedoidgipl.dbs.graphenedb.com:24789/browser/)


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
| Artist | :FAN_OF |  Group | 
| Artist | :FOUNDER_OF |  Group |  
| Artist | :ALIAS_OF |  Group | 
| Artist | :FAN_OF |  Project | 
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
| User | :FAN_OF |  Group | 
| User | :FAN_OF |  Project | 
