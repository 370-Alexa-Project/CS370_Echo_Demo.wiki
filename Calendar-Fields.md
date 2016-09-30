## What fields are present in the calendars?

We can quickly figure out which fields are present in the calendar using Python. We parse each calendar and collect the set of unique fields, then print the union of those sets.

Note that the `x-trumba-customfield` field is actually a group of user-defined fields. We can also figure out what custom fields have been defined by users in a similar manner.

The `number` type for `Event Type` is misleading, as the values are given as strings. These are likely represented as an enumeration in the calendar backend. We can print out all the values encountered for this field as well.

It turns out that there is a custom field for `Categories` in addition to the basic `categories` field, and this custom field sometimes contains multiple categories.

The `dtstamp` field is not very interesting, it appears to be just the time stamp of when the event was posted. It might be useful for asking something like "is there anything new on the calendar today?" but that's a weird question, probably not worth consideration.

iCalendar supports recurring events through the use of special rulesets. These sorts of events would require special handling, so we will want to check if they are used in the school calendars.

The `categories` field maps directly to the category of the calendar.

The `x-trumba-link` field is useless.

## [An analysis of the available fields can be found here.](https://github.com/370-Alexa-Project/CS370_Echo_Demo/blob/ssu-calendar/Scraper/CalendarFields.md)

## [The latest version of the Python script used to gather these results can be found here.](https://github.com/370-Alexa-Project/CS370_Echo_Demo/blob/ssu-calendar/Scraper/calendar_fields.py)

## Additional Resources
* http://www.trumba.com/help/filter/fieldtypes.aspx
* http://eventable.github.io/vobject/