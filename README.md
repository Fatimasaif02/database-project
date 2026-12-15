# database-projectDatabase: university_events

1. Societies
   - society_id (PK, INT, AUTO_INCREMENT)
   - name (VARCHAR(120), NOT NULL, UNIQUE)
   - president_email (VARCHAR(150), NOT NULL)

2. Venues
   - venue_id (PK, INT, AUTO_INCREMENT)
   - venue_name (VARCHAR(120), NOT NULL)
   - capacity (INT, NOT NULL, CHECK capacity > 0)

3. Students
   - student_id (PK, INT, AUTO_INCREMENT)
   - roll_no (VARCHAR(40), NOT NULL, UNIQUE)
   - name (VARCHAR(120), NOT NULL)
   - department (VARCHAR(120), NOT NULL)
   - email (VARCHAR(150), NOT NULL)

4. Events
   - event_id (PK, INT, AUTO_INCREMENT)
   - society_id (FK -> Societies.society_id, INT, NOT NULL)
   - venue_id (FK -> Venues.venue_id, INT, NOT NULL)
   - title (VARCHAR(180), NOT NULL)
   - event_date (DATE, NOT NULL)
   - start_time (TIME, NOT NULL)
   - max_seats (INT, NOT NULL, CHECK max_seats > 0)
   - reg_deadline (DATE, NOT NULL, CHECK reg_deadline <= event_date)

5. Registrations
   - event_id (PK, FK -> Events.event_id, INT, NOT NULL)
   - student_id (PK, FK -> Students.student_id, INT, NOT NULL)
   - reg_date (DATE, NOT NULL)
   - attended (BOOLEAN, NOT NULL, DEFAULT FALSE)

Relationships & Key Rules:
- Societies (1) ----< (N) Events
- Venues (1) ----< (N) Events
- Events (1) ----< (N) Registrations >---- (1) Students
- Composite Primary Key on Registrations: (event_id, student_id)
- Business Rules: reg_deadline <= event_date; capacity > 0; registration closes after reg_deadline or when registrations reach max_seats; max_seats <= venue.capacity; no two events share the same venue at the same date and time.
```[cite: 1, 2]

Would you like this formatted as an ASCII Entity-Relationship (ER) diagram or Markdown table instead?
