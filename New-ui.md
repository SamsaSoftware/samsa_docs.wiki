1-> from grid to grid (1 grid per page)
   
      $layout = array(
                        0 => array(
                            "row" => 1,
                            "columns" => array(
                                0 => array(
                                    "columns" => 1,
                                    "units" => 12,
                                    "vunits" => 100,
                                    "rows" => array(
                                        0 => array(
                                            "componentname" => "scannertaskgrid",
                                            "type" => "verticalgrid"
                                        )
                                    ),
                                    "centered" => false
                                ),
                                1 => array(
                                    "columns" => 1,
                                    "units" => 0,
                                    "vunits" => 0,
                                    "rows" => array(
                                        0 => array(
                                            "componentname" => "scannertaskstepgrid",
                                            "type" => "verticalgrid"
                                        )
                                    ),
                                    "centered" => false
                                )
            
                            )
            
                        )
                    );




                    $data = array(
                        "name" => "SelectOutboundOrderline",
                        "actionExecution" => "inputform",
                        "actionResponse" => "showMessage(@name@);refreshAll();loadGrid(\"scannertaskstepgrid\");",
                        "viewId" => "viewId",
                        "link" => "Information Pickingtask",
                        "parentType" => "Workspace",
                        "objectType" => "Order",
                        "method" => "selectgridMethod" 
                    );
                    $mongoObjectFactory->createAndAdd($typeComp, (string) $returnComponentScannerTaskGrid, $typeContextMenu, $data);

