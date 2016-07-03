


# Planning

## v. 0.00 : setup and db_model  

> **[STATUS]**
> * **STARTED** : 2016/06/25
> * **FINISHED** : 2016/07/01

### TO DO

* think about how to manage the mongodb database : approximately, which collections ? 
     * Write a plan for the mongo_db structure. This plan will not really be followed, each step will be making sure it can add its data. But always used as a guidance.
* think about the different modules will come, grade their importance
     * Basically, fill the bucket.

## v. 0.01 : Import Didi's data 

### v. 0.01a : Basic one Didi xls

> **[STATUS]**
> * **STARTED** 2016/07/02
> * **FINISHED** 2016/07/03

#### TO DO

* Decide the precise db model from the data can be collected from excel files. Don't need to get all the information, just the 'real' one (all the statistics should be reimplemented)
* implement the db_model module : 
          * class Document to give all the fields of a document, even a document ; function to_db() to save the data, with an option `safe` that checks that the model corresponds to the current data model
          * function check_document_type(type='') that does the above mentioned checking
* implement the import_didi module : 
          * function read_xls take filepath of an excel file as input and add the decided data into the database.

### v. 0.01b : All Didi xls

> **[STATUS]**
> * **STARTED** 2016/07/-3
> * **FINISHED** 2016/07/03

#### TO DO

* Find the xls for all the seasons (incl. WC and Euros)
* make sure the formatting is the same and note the differences
* Adapt the code written in a to make it work with all the different versions
* [After] Add everything in the database

### v. 0.01c :  Didi's complete xls
> **[STATUS]**
> * **STARTED** : 2016/07/03
> * **ONGOING** : Expected to finish : 07/10/03

* Check the xls and figure out if there is any data in there that cannot be computed from what I have
* If so, see where does it fit in the database model
* write a function to specifically add this data or directly add it from the read_xls function
* Edit Document so that we are able to edit documents from the database using Documents if needed
* [After] Complete the database data !

### Post-Work to 'do'

* Notify Pierre to check the code, explain him how can he use it or modify it to add the data into his website's database




