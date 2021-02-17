# Use Case 1 -> Manual Transfer Zone To Destination
* Stock To Manual Transfer Zone:
    * Operator scans pallet, scans storage line (has to be a "manual" line) and enters the location number of the line
    * If the location is available (not occupied by another pallet, not booked by an AGV) the operator needs to select the destination group and type of the line where the pallet will be placed.
    * The operator has the option of adding more transfer zone locations, if the pallet is too large and it cannot fit on only one location.
    * The operator finishes the flow by creating a picking task for the pallet.

![stock_to_transfer_1](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/stock_to_transfer_1.png) 

![stock_to_transfer_2](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/stock_to_transfer_2.png) 

* Select Pallet Destination
    * Operator scans pallet, scans storage line and enters the location number of the line where it is placed in the transfer zone
    * Operator gets shown a possible destination and confirms it (this is just an indication)

![select_final_dest_1](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/select_final_dest_1.png) 

* Manual Transfer Zone To Destination
    * Operator scans pallet
    * UI shows operator where it recommends to put the pallet
    * Operator can add extra destinations
    * Operator can choose another destination
    * Operator completes the drop off to the destinations selected

![transfer_zone_to_destination_1](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/transfer_zone_to_destination_1.png) 

![transfer_zone_to_destination_2](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/transfer_zone_to_destination_2.png) 

# Use Case 2 -> AGV Transfer To Destination

* AGV Transfer To Destination
    * Operator scans pallet, scans transfer zone line (has to be an "AGV" line) and enters location number
    * Operator selects destination group and type of the destination
    * Operator confirms action

![agv_to_dest_1](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/agv_to_dest_1.png) 

* Auto Plan AGV Tasks
    * By selecting auto plan task for execution, a destination is chosen for the AGV's picking task

![plan_agv_tasks_1](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/plan_agv_tasks_1.png) 

# Use Case 3 -> From Stock To Destination

* Pick Pallet
    * Operator scans pallet and selects group and type of the destination line

* Drop Pallet
    * Operator scans pallet and destination and confirms the drop to this destination

![stock_to_destination_1](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/stock_to_destination_1.png) 

# Use Case 4 -> Shifting Pallet

* Pick Pallet
    * Operator scans pallet, scans the location line and enters the location number where the pallet currently is

* Drop Pallet
    * Operator scans pallet, scans the location line and enters the location number where the pallet is placed

![shifting_pallets_1](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/shifting_pallets_1.png) 

# Use Case 5 -> Clean Lines And Locations

* Operator has the option to free an entire storage line or a location

![clean_lines_locations_1](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_use_cases/clean_lines_locations_1.png) 

 