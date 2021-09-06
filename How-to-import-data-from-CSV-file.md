### How to import data from CSV file
1. The function for import in the object: 

`public function importData($data, $mappings = [])`
`{`
`\Application\Controller\Log::getInstance()->AddRow('mappings importCsv');`
`// import into parent with mapped parent via external relations`
`$mappings = array(`
`);`
`$this->importParentCsv(0, "The name of object", $data, $mappings);`
`}`

2. The function for import in Workspace:

`public function importData($data)`
`{`
`$log = \Application\Controller\Log::getInstance();`
`$log->AddRow('Import >-on parent --> ' . json_encode($data));`
`$dataNew = json_decode($data, true);`
`$log->AddRow('Import >-on parent --> ' . json_encode($dataNew));`
`\Application\Controller\Log::getInstance()->AddRow('mappings importCsv');`
`$mappings = array(`
`);`
`// import into parent with mapped parent via external relations`
`$this->importParentCsv($this->getIdAsString(), "The name of object"", $dataNew[0], $mappings);`
`return "DATA IMPORTED";`
`}`



3.The function in reactfixture(This is an exmple):

`$data = array(`
`"name" => "adminimport_csv_material",`
`"actionExecution" => "inputform",`
`"viewId" => "viewId",`
`"link" => "Importa din fisier CSV/Excel",`
`"type" => "list",`
`"parentType" => "Workspace",`
`"objectType" => "Pmamaterial",`
`"method" => "importDialogMaterial",`
`"serviceName" => "",`
`"serviceMethod" => "",`
`"template" => "",`
`"scope" => "user"`
`);`

`$mObj->createAndAdd($typeComp, (string)$returnComponentMaterialGrid, $typeContextmenu, $data);`
`$workspaceD->createField($viewId, "importDialogMaterial", \Application\Document\Field::TYPE_FILE, "", "fileName", "Fisier CSV/EXCEL", true, "", "");`
`$workspaceD->createField($viewId, "importDialogMaterial", \Application\Document\Field::TYPE_BUTTON, "", "save", "Importă/actualizează materiale", true, "method", "", "importData(@fileName@);", "", "showMessage(\"@name@\");");`



4. Observations!
* The CSV file must contain columns from "mappings" and vice versa, and as a delimiter we use ";".
* On the server the import time lasts, we have to wait until all the data is imported.
* Locally only part of the CSV file is imported.