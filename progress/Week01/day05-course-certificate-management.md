# Day 5: Course & Certificate Management

**Status:** Completed  
**Phase:** Phase 0 — Learning Infrastructure  
**Week:** Week 1  
**Focus:** Building a Learning Resources and Certificate Management System in Notion

---

## 1. Learning Objectives

- Build a centralized system for managing learning resources.
- Organize courses, documentation, and educational materials.
- Track course progress and completion status.
- Manage certificate availability and achievements.
- Understand the difference between learning platforms and individual courses.
- Connect learning resources to the AI Engineering roadmap.

## 2. Topics Covered

- Notion Database Management
- Database Properties
- Select and Status Properties
- URL and Checkbox Properties
- Resource Categorization
- Course Progress Tracking
- Certificate Management
- Database Views and Filters

## 3. Practical Work

- [x] Create the Learning Resources Hub database.
- [x] Configure database properties.
- [x] Organize resources by type and provider.
- [x] Configure roadmap phase and learning status.
- [x] Add certificate tracking properties.
- [x] Create the All Resources view.
- [x] Create the Active Courses view.
- [x] Create the Certificates view.
- [x] Configure and test database filters.
- [x] Register three initial learning resources.

## 4. Database Structure

Created a centralized database named `Learning Resources Hub`.

The database is designed to manage individual learning resources rather than treating entire educational platforms as individual courses.

Examples:

- Kaggle — Intro to Machine Learning
- Python Official Documentation
- Hugging Face LLM Course

### Resource Categories

| Type | Description |
|---|---|
| Course | A specific educational course |
| Documentation | Official technical documentation |
| Tutorial | A specific tutorial |
| Book | Technical and educational books |
| Learning Path | A structured learning path |

### Resource Management Properties

The database includes properties for:

- Resource Name
- Type
- Provider
- Phase
- Status
- Priority
- Resource URL
- Cost
- Certificate Available
- Certificate Earned
- Progress
- Start Date
- Completion Date
- Notes
- Parent Platform
- Certificate URL

## 5. Database Views

Three views were created and configured.

### All Resources — Table View

Displays all registered learning resources in one centralized table.

### Active Courses — Table View

Filters resources to display courses currently in progress.

### Certificates — Table View

Displays resources with certificate availability, helping track potential and earned certificates.

All three views use the same underlying database.

## 6. Initial Learning Resources

Registered three initial resources:

| Resource | Provider | Type | Roadmap Phase |
|---|---|---|---|
| Intro to Machine Learning | Kaggle | Course | Phase 3 — Machine Learning |
| Python Official Documentation | Python | Documentation | Phase 1 — Python Engineering |
| Hugging Face LLM Course | Hugging Face | Course | Phase 5 — LLM Engineering |

These resources were registered for future learning activities. Registration does not mean that all courses have been started.

## 7. Key Takeaways

- Learning platforms and individual courses should be managed differently.
- Each database record should represent a specific, trackable learning resource.
- Notion database views can organize the same resources in different ways.
- Filters make it easier to monitor active courses and certificate opportunities.
- Connecting resources to roadmap phases improves long-term learning organization.
- A structured resource management system prevents unnecessary duplication.

## 8. Assessment

**Status:** Completed

Successfully created the Learning Resources Hub with three database views, configured database properties and filters, and registered three initial learning resources.

The system is ready to support future courses, documentation, tutorials, and certificates throughout the AI Engineering journey.

## 9. Next Steps

**Day 6 — Documenting a Learning Session**

- Practice documenting a technical learning session.
- Connect learning notes with the GitHub repository.
- Establish a consistent documentation workflow.
- Improve the connection between Notion tracking and GitHub documentation.

---

## Reflection

Today, I built a centralized resource management system for my AI Engineering learning journey.

I learned how to distinguish educational platforms from individual courses and designed a structured database to track learning resources, progress, and certificates.

This system will help me manage educational materials throughout the different phases of my roadmap.
