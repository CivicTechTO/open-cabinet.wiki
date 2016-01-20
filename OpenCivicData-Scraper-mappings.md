https://opencivicdata.readthedocs.org/en/latest/scrape/bills.html

https://github.com/CivicTechTO/open-cabinet/blob/857ee948d60478f97940a15d2143e0d3cad0316b/scraper/schema.sql

* Privy Council (PC) Number: Bill:identifier
* Date: Bill:action_date
* Chapter:
* Bill: related bill?
* Dept: Organization[:identifier](https://opencivicdata.readthedocs.org/en/latest/data/organization.html#alternate-names-identifiers) or [:name](https://opencivicdata.readthedocs.org/en/latest/data/organization.html#basics)
  * PMO: Prime Minister's Office
  * INFC: Infrastructure Canada
* Act. Bill:title
* Precis. Bill[:abstract or :summaries](https://opencivicdata.readthedocs.org/en/latest/data/bill.html#basics)
* Attachments: Bill[:documents](https://opencivicdata.readthedocs.org/en/latest/data/bill.html#documents-and-versions)