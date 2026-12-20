# Technical implementation

The project uses three independent Power Automate cloud workflows. Expressions below reflect the confirmed implementation structure, with private form URLs and field identifiers replaced by placeholders.

## 1. Event organiser flow

**Trigger:** Microsoft Forms — When a new response is submitted.

1. Get response details.
2. Compose EventID using a timestamp-based identifier:

   ```text
   concat('EVT-', formatDateTime(utcNow(), 'yyyyMMddHHmmss'))
   ```

3. Compose AttendanceLink using the event identifier and the student form's prefilled parameter:

   ```text
   concat(
     '<ATTENDANCE_FORM_URL_WITH_EVENT_ID_PARAMETER>',
     outputs('Compose_EventID')
   )
   ```

4. Compose QRLink by URL-encoding the student attendance link. This builds a QR image URL; it does not save an image file.

   ```text
   concat(
     'https://quickchart.io/qr?text=',
     uriComponent(outputs('Compose_AttendanceLink'))
   )
   ```

5. Compose the manual attendance link using the separate organiser form:

   ```text
   concat(
     '<MANUAL_ATTENDANCE_FORM_URL_WITH_EVENT_ID_PARAMETER>',
     uriComponent(outputs('Compose_EventID'))
   )
   ```

6. Excel Online (Business) — Add a row to `EventTable` in `Event_db.xlsx`.
7. Office 365 Outlook — Send an organiser email with event and attendance links.

The Event ID connects the event and subsequent attendance entries. Timestamp formatting to seconds does not guarantee uniqueness in concurrent execution.

## 2. QR attendance flow

**Trigger:** Student attendance form submission.

1. Get response details.
2. List registered rows in the event table.
3. Iterate through retrieved event rows using `For each`.
4. Compare the registered Event ID and submitted Event ID using string conversion and whitespace trimming:

   ```text
   trim(string(items('For_each')?['EventID']))
   ```

   ```text
   trim(string(outputs('Get_response_details')?['body/<FORM_FIELD_ID>']))
   ```

5. If the IDs match, write a row to `AttendanceTable`. Enrich the form submission with event name, date, time, campus and location from the matching event record; apply timestamp conversion; set `EntryType` to `QR`.
6. The False branch has no action for that event row.

The comparison is evidence of event matching, not proof of duplicate prevention or guaranteed record-level identity verification.

## 3. Manual attendance flow

**Trigger:** Organiser's manual attendance form submission.

The manual workflow mirrors the core structure of QR processing: retrieve the form response and registered event rows, iterate over events, compare Event IDs, enrich the matched record and insert into the shared attendance table.

The stored Event ID is compared directly against a trimmed text expression derived from the submitted form. Setting `EntryType = Manual` allows combined reporting with QR records. Consistent trimming on both sides is a recommended refinement.

The manual link is intended for organiser use rather than distribution to students.

## Data dictionary

### EventTable — Event_db.xlsx

| Field group | Purpose |
| --- | --- |
| EventID | Identifier generated on event creation |
| EventName, EventDate, EventTime | Event details |
| Campus, Location | Event location information |
| Organiser details, Organiser School, Organiser Group | Responsible team and organiser context |
| Format, Course Code | Event classification |
| AttendanceLink, QRLink, Manual Link | Event-specific generated links |

### AttendanceTable — AttendanceData.xlsx

| Field | Purpose |
| --- | --- |
| Timestamp | Timestamp stored by attendance workflow |
| StudentEmail | Form responder email or organiser-entered student email |
| EventID | Associates the submission with a registered event |
| EventName, EventDate, EventTime, Campus, Location | Metadata from matching event |
| Guests | Number of non-student guests reported |
| EntryType | QR or Manual |

Both entry methods write to the same structured table. The event and attendance workbooks reside in Microsoft 365 storage; Power BI draws on the structured datasets.

## Reporting definitions

- **Registered events:** distinct Event IDs in the event table.
- **Attendance records:** count of nonblank Event IDs in the attendance table.
- **Distinct student email values:** distinct populated email values; not a verified count of unique individuals.
- **QR adoption:** QR attendance records divided by total attendance records.
- **Records per registered event:** attendance record count divided by registered event count for the selected period; reconcile unmatched records before operational use.
- **Repeat engagement:** distinct email values linked to more than one Event ID in the snapshot.

## Reproducibility and privacy

These are explanatory workflow expressions rather than a runnable import package. To recreate the prototype in a permitted test tenant, create the forms and tables with synthetic data, generate new prefilled form URLs, configure owner-approved connections and review privacy/security settings. Do not reuse institutional links or data.

The portfolio dataset includes seeded demonstration records. It is not provided publicly; analytical results are illustrative. No university-wide deployment or quantified improvement is claimed.
