New Database communication

In every execution we have  Database::setAutocommit(false);  this means that commits in db will be done all at once at then end of transaction

If we set  Database::setAutocommit(true); then it will use the old flow, every time something is added in db is commited also.

(we will use autocommit on true only for big imports or many adds in db)

We can also try to make transaction longer in db : db.adminCommand( { setParameter: 1, transactionLifetimeLimitSeconds: 90 } )  
->(we didnt test with this one)

at the end of each Database::setAutocommit(false);  we need to do   Database::commitTransaction();

and in each try catch (\Exception $e) {

            Database::abortTransaction();

            $workspace->closeThread($tId);

            $log = Log::getInstance();

            $log->AddException(" EXCEPTION : " . $e);

        }