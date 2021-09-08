### 1. User Manual : https://docs.google.com/document/d/1DVsY7qLxn4z1W7wMUxPbbkQrpPaX6qOM/edit#heading=h.30j0zll

In this project we have the Workspace.php and objects such as:
* Calendarday.php
* Customer.php
* Customercontact.php
* Customerofferday.php
* Employee.php
* Employeeofferday.php
* Offer.php
* Offerdetail.php
* Offerline.php
* Offerproductgroup.php
* Partenercompanie.php
* Partenercompaniecontact.php
* Partenercompanieofferday.php
* Planner.php
* Plannerdetail.php
* Product.php
* Productgroup.php
* Productofferday.php
* Project.php
* Projectdoscment.php
* Projectprodcutgroup.php
* Task.php
   
In Workspace.php we have the following functions:

1. For import products, planners, partnercompanie, productgroups.

* `public function importProductGroupData($data){};`
* `public function importPartenerCompanieData($data){};`
* `public function importPlannerData($data){};`
* `public function importProductsData($data){};`

 * How to import data from CSV file:  https://github.com/SamsaSoftware/samsa_docs/wiki/Lindab---How-to-import-data-from-CSV-file

2.  The function wich is called when we activate the Workspace :
* `public function activate(){};`

* How to export/import/update UI and activate Workspace: https://github.com/SamsaSoftware/samsa_docs/wiki/How-to-export-import-update-UI,-activate-Workspace

* In backend to start the application login with user “admin@lindab.ro” and password”12345” and select “Administrare” → “Workspaces” → double click on “Workspace_611f50d7f3281” and press the “Activate” button.

Here we configure:
* - the organization,
* - master data such as: curencytype, status, documetstatus, raiting, project, employeetype, offerstatus, projectstatus, judettype.

Example:

`$masterdata = $workspaceD->getInstances("Masterdata");`

`$masterdataid = (string)$masterdata[0]->_id['$id'];`

`$dataMasterTable = array(`

`"name" => "CURRENCYTYPE",`

`"items" => "[`

`{\"recid\":\"0\",\"type\":\"LEI\", \"select\":\"LEI\"},`

`{\"recid\":\"1\",\"type\":\"EURO\", \"select\":\"EURO\"}]",`

`"scope" => "user"`

`);`

`$mongoObjectFactory->createAndAdd('Masterdata', $masterdataid, $typeMasterTable, $dataMasterTable);`

*  How to create field: https://github.com/SamsaSoftware/samsa_docs/wiki/Create-field
