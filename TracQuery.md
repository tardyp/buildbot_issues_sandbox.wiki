# Trac Ticket Queries
(XXX macro: "Trac[[GuideToc]]")

In addition to [[reports|TracReports]], Trac provides support for *custom ticket queries*, used to display lists of tickets meeting a specified set of criteria. 

To configure and execute a custom query, switch to the *View Tickets'' module from the navigation bar, and select the ''Custom Query* link.

## Filters
When you first go to the query page the default filters will display all open tickets, or if you're logged in it will display open tickets assigned to you.  Current filters can be removed by clicking the button to the right with the minus sign on the label.  New filters are added from the pulldown list in the bottom-right corner of the filters box.  Filters with either a text box or a pulldown menu of options can be added multiple times to perform an *or* of the criteria.

You can use the fields just below the filters box to group the results based on a field, or display the full description for each ticket.

Once you've edited your filters click the *Update* button to refresh your results.

## Navigating Tickets
Clicking on one of the query results will take you to that ticket.  You can navigate through the results by clicking the *Next Ticket'' or ''Previous Ticket'' links just below the main menu bar, or click the ''Back to Query* link to return to the query page.  

You can safely edit any of the tickets and continue to navigate through the results using the *Next/Previous/Back to Query'' links after saving your results.  When you return to the query ''any tickets which was edited* will be displayed with italicized text.  If one of the tickets was edited such that [[style="color: grey">it no longer matches the query criteria </span>)]|[html(<span]] the text will also be greyed. Lastly, if **a new ticket matching the query criteria has been created**, it will be shown in bold. 

The query results can be refreshed and cleared of these status indicators by clicking the *Update* button again.

## Saving Queries

While Trac does not yet allow saving a named query and somehow making it available in a navigable list, you can save references to queries in Wiki content, as described below.

### Using [[TracLinks]]

You may want to save some queries so that you can come back to them later.  You can do this by making a link to the query from any Wiki page.

    [[Active tickets against 1.0|query:status=new|assigned|reopened&version=1.0]]
    


Which is displayed as:
  [[Active tickets against 1.0|query:status=new|assigned|reopened&version=1.0]]

This uses a very simple query language to specify the criteria (see [[Query Language|TracQuery#[[QueryLanguage]]]]).

Alternatively, you can copy the query string of a query and paste that into the Wiki link, including the leading `?` character:

    [[Assigned tickets by owner|query:?status=new&status=assigned&status=reopened&group=owner]]
    


Which is displayed as:
  [[Assigned tickets by owner|query:?status=new&status=assigned&status=reopened&group=owner]]

### Using the `(XXX macro: "TicketQuery")` Macro

The [[TicketQuery]] macro lets you display lists of tickets matching certain criteria anywhere you can use [[WikiFormatting]].

Example:

    [[TicketQuery(version=0.6|0.7&resolution=duplicate)]]


This is displayed as:
  [[TicketQuery(version=0.6|0.7&resolution=duplicate)]]

Just like the [[query: wiki links], the parameter of this macro expects a query string formatted according to the rules of the simple [wiki:[[TracQuery]]#[[QueryLanguage]] ticket query language|TracQuery#[[UsingTracLinks]]]].

A more compact representation without the ticket summaries is also available:

    [[compact)]|[TicketQuery(version=0.6|0.7&resolution=duplicate,]]
    


This is displayed as:
  [[compact)]|[TicketQuery(version=0.6|0.7&resolution=duplicate,]]

Finally if you wish to receive only the number of defects that match the query using the ``count`` parameter.


    [[count)]|[TicketQuery(version=0.6|0.7&resolution=duplicate,]]
    


This is displayed as:
  [[count)]|[TicketQuery(version=0.6|0.7&resolution=duplicate,]]


### Query Language

`query:` [[TracLinks]] and the `(XXX macro: "TicketQuery")` macro both use a mini “query language” for specifying query filters. Basically, the filters are separated by ampersands (`&`). Each filter then consists of the ticket field name, an operator, and one or more values. More than one value are separated by a pipe (`|`), meaning that the filter matches any of the values.

The available operators are:
|| **=** || the field content exactly matches the one of the values ||
|| **~=** || the field content contains one or more of the values ||
|| **!^=** || the field content starts with one of the values ||
|| **$=** || the field content ends with one of the values ||

All of these operators can also be negated:
|| **!=** || the field content matches none of the values ||
|| **!~=** || the field content does not contain any of the values ||
|| **!!^=** || the field content does not start with any of the values ||
|| **!$=** || the field content does not end with any of the values ||

----
See also: [[TracTickets]], [[TracReports]], [[TracGuide]]
