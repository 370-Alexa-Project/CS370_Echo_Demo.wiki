# What fields are present in the calendars?

We can quickly figure out which fields are present in the calendar using Python. We parse each calendar and collect the set of unique fields, then print the union of those sets.

Note that the `x-trumba-customevent` field is actually a group of user-defined fields. We can also figure out what custom fields have been defined by users in a similar manner.

The `number` type for `Event Type` is misleading, as the values are given as strings. These are likely represented as an enumeration in the calendar backend. We can print out all the values encountered for this field as well.
```python
#!/usr/bin/env python2.7

from operator import add

"""
The following third-party libraries are required to run this script.
They can be installed with pip:

pip install requests vobject

"""
import requests
import vobject

CALENDAR_URL_TEMPLATE = "https://25livepub.collegenet.com/calendars/{}.ics"
CALENDARS = [
    "Highlighted_Event",
    "Arts_and_Entertainment",
    "Athletics_New",
    "Club_and_Student_Organizations",
    "Community_and_Alumni",
    "Diversity_Related",
    "Lectures_and_Films",
    "Student_Calendar",
    "Classes_and_Workshops"
]

def fetch(name):
    response = requests.get(CALENDAR_URL_TEMPLATE.format(name))
    if response.ok:
        return vobject.readOne(response.text)
    else:
        return None

def get_events(cal):
    return cal.vevent_list


def get_basic_fields(event):
    return event.contents.keys()

def get_categories(event):
    return event.categories.value

def get_custom_fields(event):
    for field in event.x_trumba_customfield_list:
        fid = int(field.params['ID'][0])
        name = field.params['NAME'][0]
        kind = field.params['TYPE'][0]
        yield (fid, name, kind)

def get_event_types(event):
    for field in event.x_trumba_customfield_list:
        if int(field.params['ID'][0]) == 12:
            yield field.value


def reduce_events(filt, events):
    return reduce(set.union, [set(filt(event)) for event in events])


if __name__ == "__main__":
    events = reduce(add, [get_events(fetch(c)) for c in CALENDARS])

    print
    print "Basic Fields:"
    for field in reduce_events(get_basic_fields, events):
        print field

    print
    print "Categories:"
    for category in reduce_events(get_categories, events):
        print category

    print
    if any(len(event.categories.value) > 1 for event in events):
        print "some events are tagged with multiple categories"
    else:
        print "each event has only one category"

    print
    print "Custom Fields:"
    for fid, name, kind in reduce_events(get_custom_fields, events):
        print "({}, {}, {})".format(fid, name, kind)

    print
    print "Event Types:"
    for etype in reduce_events(get_event_types, events):
        print etype
```

Result:
```
Basic Fields:
dtstamp
x-microsoft-cdo-alldayevent
description
dtend
dtstart
categories
uid
x-trumba-customfield
summary
x-trumba-link
location

Categories:
Club and Student Organizations
Community and Alumni
Student Calendar
Highlighted Event
Classes and Workshops
Lectures and Films
Diversity Related
Athletics
Arts and Entertainment

each event has only one category

Custom Fields:
(13404, Event Contact Name, SingleLine)
(12515, Open to the Public, Boolean)
(3138, Categories, SingleLine)
(13403, Ticket Sales Website, Url)
(12516, Event Sponsor, SingleLine)
(3124, General Admission Fee, SingleLine)
(13406, Event Contact Email, SingleLine)
(13405, Event Contact Phone, SingleLine)
(3111, S.S.U. Student Admission Fee, SingleLine)
(12, Event Type, number)
(3109, Web Site, SingleLine)

Event Types:
Intramurals
Tournament
Health And Wellness
Lecture/Reading
Presentation
Practice
Workshop/Seminar/Training
Fair/Festival
Game
Rehearsal/Audition
Performance
Film, Video, Movie
Meeting
Class
Reception/Social
```

The `dtstamp` field is not very interesting, it appears to be just the time stamp of when the event was posted. It might be useful for asking something like "is there anything new on the calendar today?" but that's a weird question, probably not worth consideration.

The `categories` field maps directly to the category of the calendar.

The `x-trumba-link` field is useless.

# Additional Resources
* http://www.trumba.com/help/filter/fieldtypes.aspx
* http://eventable.github.io/vobject/