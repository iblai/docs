# Analytics: Audit

![The Audit analytics tab on its Agent view, with user, date range, and action filters and a table of configuration changes to agents](../images/analytics/audit.webp)

## Overview

The Audit tab records who did what: changes to agents, and events across the platform. See also [OS Analytics: Audit](../../os/analytics/audit.md).

## Target Audience

**Administrator**

## Features

#### Agent / Platform
Switch between the agent's change log and the platform-wide log. The switch appears for organization administrators and users with audit-log permission.

#### Agent log
**User**, **Action**, and **Time**, filterable by user (**Search for User**), date range, and action: **Create**, **Update**, or **Delete**.

Each row shows the user who made the change, or **Anonymous** when no user is attached to it (document training, for example); what changed and on which object, for example an updated system prompt on a named agent; and how long ago it happened.

#### Platform log
**Timestamp**, **Event / Action**, **Actor**, **Resource**, **IP Address**, and **Details**. Filter by event type, action, actor username or email, and date range; **Clear filters** resets them. Click **View** to open the full **Audit entry**.

- **Event type**: Login, Logout, Failed login, Password change, Export, File download, API call, Student record viewed, Grade change, or Admin action.
- **Action**: Create, Update, Delete, or Access.
- Timestamps are in your time zone; the column header shows the offset, for example _GMT+1_.
- **Event / Action** reads, for example, _Login · Security event_ or _Create · Model change_.
- Under the table, _Showing X of Y entries_ gives the match count. Above 1,000 matches, a banner also suggests narrowing the date range instead of paging through them all.

#### Audit entry
![The Audit entry side panel for an Update, showing its timestamp, action, actor, resource, IP address, and entry ID, and a Changes table with Field, Before, and After columns](../images/analytics/audit_entry.webp)

**View** opens the full entry in a read-only side panel:

- the timestamp, action, actor, resource, IP address, and entry ID
- for create, update, and delete entries, **Changes**: each field that changed, with its value before and after
- for security events (Login, Export, and so on), **Metadata**: the details recorded with the event

## How to Use

#### Step 1: Pick the log
Choose **Agent** or **Platform**.

#### Step 2: Narrow it
Filter by person, action, or dates to find the change you are looking for, then click **View**.
