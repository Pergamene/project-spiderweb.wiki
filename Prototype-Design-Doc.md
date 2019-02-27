# Summary

The prototype for Project Spiderweb is meant to provide users with a way to create Pages with advanced content and powerful relationship functionality between pages.  The prototype should feel like a fully functioning product but does not need to be the cleanest user experience or have finer details.

## User Stories

* As a user, I should be able to create/modify/delete Pages, including its a title and summary.  Pages should be defined under a Page template, showing different Property, Detail, and Relation options depending on the configuration of the template.
* As a user, I should be able to search for a Page based on its title and have an overview page, potentially showing the last 10 updated pages.
* As a user, I should be able to create/modify/reorder/delete Details on a page in markdown-like format.  I should be able to preview the markdown and update any Page links referenced in the markdown at Preview.
* As a user, I should be able to create/modify/reorder/delete Properties on a Page, defining a key, value, and value type.  Keys should be searchable and I should be able to create/modify/delete Property keys.
* As a user, I should be able to create/modify/delete Relations between two pages, defining the Relation key, and the associated page.  Relation keys should be searchable and I should be able to create/modify/delete Relation keys.  A Relation key has a value and a Reciprocal value (e.g. <Agent> owns <Patient> and <Patent> owned by <Agent>).

Note that the prototype specifically does not cover:

* Page Template editing.
* Maps, and coordinates on the Maps
* Calendars, and events on the Calendars
* Enum Properties, and Enum Property pages
* Pivot tables
* Advanced Searching of pages
* Collaboration: Public, Link Only, Versioning
* Campaign Management

# Design

## Features

### Page Templates

A Page Template is a user-defined configuration of what options are available for a Page that is set to that Page Template.  For example, a Page Template should determine what Properties are the default for a Page (e.g. a Person Page may have the default properties, `Age`, `Gender`, `Occupation`, etc.) and whether or not a Page has coordinates on a map.

Page Templates will start as something that Admins define directly in the database, but the data structure will be structured for easy manipulation beyond the initial prototype design.

### Pages

A Page is an object that has a title, summary, and Page Template.  Depending on the Page Template, a Page may also have:

* the ability to set coordinates, events, Properties, Details, and Relations
* predefined Properties Details, and Relations

Updating Page titles does not alter existing Relations and the Relations' text (at least for the prototype), nor will deleting a Page remove the Relation link.  Instead, a user may always be able to navigate back to a deleted Page if they hit the Page Id directly or if the Page Id is set in existing links.  Rather, deleted Pages will no longer show in searches.  A deleted Page will also show a banner indicating it is deleted and uneditable with the ability to revert the delete.

### Details

A Detail is an Advanced Markdown text area within a Page that supports:

* External links
* Page Relation links
* Headers
* Text styling: bold, italic, underline.
* Line breaks
* Inline images (future)

There can be many Details on one page, and they do have a defined order.  However, Details are not shared across pages.

## Components

## Infrastructure

## Architecture

## Data Model

## API

## Monitoring

### Loggging

### Alerting

### Healthchecks

# Risks

## General Concerns

## Dependencies

## Scalability

### Load

### Performance

## Testing

### Functional Testing

### API Testing

### Integration/E2E Testing

### Stress Testing

# Appendix

## Appendix A