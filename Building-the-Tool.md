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


# UX concepts

User stories

Facebook integration

# Milestones

Planning to track all milestones and progress using github issues
- need to set that up
