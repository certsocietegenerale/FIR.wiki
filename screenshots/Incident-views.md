## Dashboard

![dashboard](https://github.com/user-attachments/assets/1f25b257-383c-45ef-870b-d32a12f52aed)

The dashboard is split in two. At the top, you have a list of the starred incidents. You can star/unstar any incident by just clicking on the star icon in any incident list.

Then, there is tabs, that can contain any view interesting for the incident handler. By default, FIR has the following tabs:

* `Open`: list of incidents with the status `Open`
* `Closed`: list of incidents with the status `Blocked`
* `Old`: list of the top 20 incidents with the status `Open` that have not received the love they deserved recently
* `Tasks`: this is provided by the [fir_todos](https://github.com/certsocietegenerale/FIR/tree/master/fir_todos) plugin, and will display all todo items with `CERT` as accountable

![dashboard_tasks](https://github.com/user-attachments/assets/b4e8d759-accb-4da5-9cb6-9032f869b52b)

## Incidents and events

The `Incidents` and `Events` panes are an unfiltered list of all the incidents and events. In FIR nomenclature, incidents are events that have escalated and that need actions to be taken (identification, containment, eradication, etc.). This is why an "Actor" and a "Plan" appear when you click on the "Is an incident" checkbox.

You can use these views to sort and search through incidents or events.

Incidents and events will display differently depending on their status:

* `Blocked` incidents will be displayed in red
* `Closed` incidents will be grayed out

![incidents](https://github.com/user-attachments/assets/6fcb3794-b3b5-413a-81b7-11b35be67237)

## Searchbar

In all FIR views, you will always have a searchbar at your disposal at the top of the webpage. The search bar will search by default in incidents' and events' subject, description, and comments. This search bar has support for:
- Logical operators: `&&`, `||` and `!`. The operator `&&` is optional (Spaces are considered to be logical `&&`)
- quotes: `"`.
- brackets: `(` and `)`
- Escape operator: `\`. For example, `\"` will be considered a litteral `"` and not as a quote.


 You can also use some meta-keywords for more advanced filtering:

* `bl` - Will search for business lines. `bl:demo` will yield results for all incidents of business line `demo` (including incidents of BLs under demo)
* `category` - Will search for the specified term in the `category` field.
* `status` - E.g. `status:open` will only show open incidents.
* `artifact` - This keword will only show incidents having a specific aftifact
* `id` - The incident id
* `plan` - Will search for the specified term in the plan field
* `starred` - accepted value for True are : `true`, `1`, `yes`, `y`. Everything else is considered as False
* `opened_by` - the name of the user who opened the ticket
* `severity` - Will search for the specified term in the severity field
* `tlp` - Will search for the specified term in the TLP field

To search for 
- All non-closed incidents regarding a phishing incident on John Doe's mailbox,
- And, all incidents from the business line `Demo Business Line 1`

You would use a query like `artifact:"john.doe@mailbox.com" && (!status:Close && category:phishing) || bl:"Demo Business Line 1"`. The symbols `&&` are optional and could be removed.
