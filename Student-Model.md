# Student Model

## Importing Students

When students are imported they are also added to a **section** (this is a convenience and it would be easy to relax this restriction - this might be useful for updates for example). Duplicate students and enrollments are not allowed. Duplicate students are identified on import (or when manually created) by their **guid** value, duplicate enrollments are identified by **student_id, section_id**. Student uniqueness is enforced at the database level.

### Initial Import

### Import With Duplicates

