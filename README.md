# Youth Space Finder

**Find a Space. Bring an Idea to Life. Make an Impact.**

Youth Space Finder is a student-driven platform that connects student organizations and independent student initiatives with community spaces for events, workshops, meetings, and service activities. Space providers include libraries, churches, community centers, private halls, and other community partners.

## Vision

A community where every student-led initiative has access to the space and opportunity needed to make a difference. No meaningful student initiative should be held back because it can't find a place to begin.

## Mission

To bridge the gap between student organizations seeking event spaces and community venues with available capacity by creating a centralized, accessible, and student-friendly space discovery platform.

**Core value proposition:** We connect student initiatives with spaces, so students can focus on creating meaningful community impact.

## Objectives

- Provide a centralized directory of available community spaces.
- Connect student-led organizations with venue providers.
- Make free, discounted, and sponsored spaces easier to discover.
- Simplify the process of finding and requesting event spaces.
- Increase visibility of student-led community activities.
- Encourage youth leadership, collaboration, and community engagement.

## Scope

| In scope | Out of scope |
| --- | --- |
| Discover available venues | Raising funds for student initiatives |
| Connect students with space providers | Collecting donations |
| Display availability and time slots | Managing fundraising campaigns |
| Facilitate venue requests | Distributing grants |
| Promote student-led events | Managing individual initiative budgets |
| Provide a centralized space directory | Processing venue payments |

Students can fundraise for their events on their own. Youth Space Finder doesn't take part in or manage fundraising. Each initiative is responsible for its own event planning, fundraising, and execution. When a venue charges a fee, the initiative and the host arrange payment directly.

## Roles

| Role | Who | Workflow | Data models |
| --- | --- | --- | --- |
| Student | Registers an initiative and requests spaces | [student-workflow.md](student-workflow.md) | [student-data-models.md](student-data-models.md) |
| Reviewer | Trusted adult (the club advisor for school clubs) who reviews initiatives and space requests | [reviewer-workflow.md](reviewer-workflow.md) | [reviewer-data-models.md](reviewer-data-models.md) |
| Host | Venue that lists spaces and approves requests | [host-workflow.md](host-workflow.md) | [host-data-models.md](host-data-models.md) |
| Admin | Verifies hosts and reviewers, handles reports and disputes | [admin-workflow.md](admin-workflow.md) | [admin-data-models.md](admin-data-models.md) |

## Feature specs

- [Initiative registration](initiative-registration.md)
- [Host registration (new and returning hosts)](host-registration.md)
- [Reviewer registration](reviewer-registration.md)
- [Host space listing](Host-space-listing.md)
- [Address validation](address-validation.md)

Overview of all entities and statuses: [data-models.md](data-models.md)

## Request flow

**Initiative:** Draft → Reviewer review → Admin review → Approved

**Space request:** Student requests a space → Reviewer approves → Host approves → Confirmed → Completed
