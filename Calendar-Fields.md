## What fields are present in the calendars?

We can quickly figure out which fields are present in the calendar using Python. We parse each calendar and collect the set of unique fields, then print the union of those sets.

Note that the `x-trumba-customevent` field is actually a group of user-defined fields. We can also figure out what custom fields have been defined by users in a similar manner.

The `number` type for `Event Type` is misleading, as the values are given as strings. These are likely represented as an enumeration in the calendar backend. We can print out all the values encountered for this field as well.

It turns out that there is a custom field for `Categories` in addition to the basic `categories` field, and this custom field sometimes contains multiple categories.

The `dtstamp` field is not very interesting, it appears to be just the time stamp of when the event was posted. It might be useful for asking something like "is there anything new on the calendar today?" but that's a weird question, probably not worth consideration.

The `categories` field maps directly to the category of the calendar.

The `x-trumba-link` field is useless.

## Result

### Basic Fields
* dtstamp
* x-microsoft-cdo-alldayevent
* description
* dtend
* dtstart
* categories
* uid
* x-trumba-customfield
* summary
* x-trumba-link
* location

### Categories
* Club and Student Organizations
* Community and Alumni
* Student Calendar
* Highlighted Event
* Classes and Workshops
* Lectures and Films
* Diversity Related
* Athletics
* Arts and Entertainment

*each event has only one category*

### Locations (count)
68

### Custom Fields (id, name, type)
* (13404, Event Contact Name, SingleLine)
* (12515, Open to the Public, Boolean)
* (3138, Categories, SingleLine)
* (13403, Ticket Sales Website, Url)
* (12516, Event Sponsor, SingleLine)
* (3124, General Admission Fee, SingleLine)
* (13406, Event Contact Email, SingleLine)
* (13405, Event Contact Phone, SingleLine)
* (3111, S.S.U. Student Admission Fee, SingleLine)
* (12, Event Type, number)
* (3109, Web Site, SingleLine)

### Custom Event Types
* Intramurals
* Tournament
* Health And Wellness
* Lecture/Reading
* Meeting
* Practice
* Workshop/Seminar/Training
* Fair/Festival
* Game
* Rehearsal/Audition
* Performance
* Film, Video, Movie
* Presentation
* Class
* Reception/Social

### Custom Categories
* Club and Student Organizations
* Performing Arts
* Search - Extended Ed
* Open To General Public
* Community and Alumni
* Search - External
* Student Event
* Reoccurring Event
* Search - Club Event
* Student Calendar
* Weekly Greek Meeting
* Diversity Related
* Athletics
* Social/Celebration
* Tickets will be required for admittance
* Calendar - Meeting
* Search - Departmental Event
* Highlighted Event
* Tech Services Support will be needed
* Arts and Entertainment
* Lectures and Films
* Classes and Workshops
* Sporting Event
* Calendar - Please consider my event for the main community page

*some events are tagged with multiple custom categories*

## Python
```python
#!/usr/bin/env python2.7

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


def make_value_getter(key):
    def get_values(event):
        for content in event.contents.get(key, ()):
            for item in content.value:
                yield item
    return get_values

get_categories = make_value_getter('categories')
get_location = make_value_getter('location')

def get_custom_fields(event):
    for field in event.x_trumba_customfield_list:
        fid = int(field.params['ID'][0])
        name = field.params['NAME'][0]
        kind = field.params['TYPE'][0]
        yield (fid, name, kind)

def make_custom_field_getter(match_fid):
    def get_custom_field(event):
        for field in event.x_trumba_customfield_list:
            fid = int(field.params['ID'][0])
            if fid == match_fid:
                yield field.value
    return get_custom_field

get_custom_event_types = make_custom_field_getter(12)

def get_custom_categories(event):
    getter = make_custom_field_getter(3138)
    for value in getter(event):
        for category in value.split(', '):
            yield category


def reduce_events(events, filt):
    # Returns the union of the sets of items filtered from events by filt.
    return reduce(set.union, [set(filt(event)) for event in events])


def count_iter(it):
    # Returns the number of iterations before the iterator stopped.
    # Don't pass an infinite iterator ;)
    return sum(1 for _ in it)


def events_have_multiple_values(events, filt):
    return any(count_iter(filt(event)) > 1 for event in events)


if __name__ == "__main__":
    from functools import partial
    from operator import add

    events = reduce(add, [get_events(fetch(c)) for c in CALENDARS])
    reducer = partial(reduce_events, events)

    # Some helpers to emit Markdown
    def heading(text):
        print
        print "### {}".format(text)
    def bullet(text): print "* {}".format(text)
    def italic(text): print "*{}*".format(text)

    def bullet_list(it): map(bullet, it)
    def bullets(filt): bullet_list(reducer(filt))

    def section(text, filt):
        heading(text)
        bullets(filt)

    def note_multiple_values(filt, yes, no):
        print
        italic(yes if events_have_multiple_values(events, filt) else no)

    section("Basic Fields", get_basic_fields)

    section("Categories", get_categories)
    note_multiple_values(
        get_categories,
        "some events are tagged with multiple categories",
        "each event has only one category"
    )

    heading("Locations (count)")
    print count_iter(reducer(get_location))

    heading("Custom Fields (id, name, type)")
    bullet_list(
        "({}, {}, {})".format(fid, name, kind)
        for fid, name, kind in reducer(get_custom_fields)
    )

    section("Custom Event Types", get_custom_event_types)

    section("Custom Categories", get_custom_categories)
    note_multiple_values(
        get_custom_categories,
        "some events are tagged with multiple custom categories",
        "each event has only one custom category"
    )
```

## Additional Resources
* http://www.trumba.com/help/filter/fieldtypes.aspx
* http://eventable.github.io/vobject/