#Basics

This wiki page covers some of the features of Language B, a domain-specific language (DSL) for modelling computer-interpretable guidelines (CIGs) using medical logic modules (MLMs).

## Sample CIG in Language B
    maintenance: 
        title: ART_eligibility_in_patients_from_5_years_with_mild_HIV;;
        mlmname: ART_eligibility_in_patients_from_5_years_with_mild_HIV;;
        arden: version 2.5;;
        version: 1.0;;
        institution: UCT;;
        author: Yamiko Joseph Msosa;;
        specialist: ;;
        date: 2016-07-09;;
        validation: testing;;

    library: 
        purpose: Determine ART eligibility in patients from 5 years;;
        explanation: Reads conditions for determining ART eligibility in patients 
            from 5 years with mild HIV and specifies appropriate recommended
            actions;;
        keywords: HIV, ART, eligibility, Criteria;;
        citations: ;;
        links: ;;

    knowledge:
        type: data_driven;;

        data: 
		    /* Read last HIV test result, ART status, CD4 count, 
                     * HIV clinical stage, and age of the patient */    	
        	ART_status := read last {On ART};
          	HIV_rapid_test_result := read last {HIV rapid test result};
          	CD4_count_test_result := read last {CD4 count};
          	WHO_clinical_stage := read last {WHO clinical stage};
        	age := read last {age};
        	
        	/* Defining thresholds and values */
        	positive := "positive";
        	not_on_ART := "No";
        	asymptomatic_to_mild_HIV := "WHO stage 1/2";
        	CD4_count_threshold := 350; // age in weeks  	
        	child_minimum_age := 260; // age in weeks  	
        	dashboard := DESTINATION{patient dashboard};	
        ;;

        evoke: ;;

        logic:
        	if (ART_status = not_on_ART and HIV_rapid_test_result = positive and
        	  CD4_count_test_result <= CD4_count_threshold and 
                  WHO_clinical_stage = asymptomatic_to_mild_HIV and
        	  age >= child_minimum_age) then
        		CONCLUDE TRUE;
        	else
        		CONCLUDE FALSE;	
        	endif
        ;;

        action: 
        	write "Flag patient for ART" at dashboard; 
        ;;

    end:
	
## Medical Logic Module (MLM) Structure
A Medical Logic Module consists of three parts or categories, namely _maintenance_, _library_ and _knowledge_.
These categories are marked with their corresponding names and a colon.
The categories make up the top level of the MLM structure as presented in the following (incomplete) MLM:

    maintenance:
      /* maintenance slots appear here */

    library:
      /* here goes the library metadata */

    knowledge:
      /* actual program logic goes here */

###Maintenance category

The maintenance category contains general metadata about the MLM such as author, date of creation, title, etc.

In the sample MLM, the metadata consists of `title`, `mlmname`, `arden` version requirement, `institution`, `author`, `specialist`, `date` and `validation` slots. Many of these slots are self-explanatory.

For mlmname only letters, digits and underscores are allowed (no spaces).
For validation the valid values are:

* `production` - MLM is production ready
* `research` - MLM is for research purposes
* `testing` - MLM is used for debugging and sharing
* `expired` - MLM is no longer in use

Slots that are not required may be left blank. These are `institution`, `author` and `specialist`.

###Library category

The library category contains metadata that allows one to categorize the MLM and to put it in context of scientific research.

The slots are `purpose`, `explanation`, `keywords`, `citations` and, optionally, `links`. All of these fields may be left blank if the information is not available.

###Knowledge category

This is where the actual code goes.
The Knowledge category consists of the slots:

* `type` - This is always `data-driven`
* `data` - In this slot, data may be read from a database or initialized from constants
* `evoke` - This slot tells when the MLM should be triggered. At the moment this is not implemented in this runtime
* `logic` - This slots contains program logic needed to make a decision. It can either conclude to `false` or to `true`.
* `action` - If the `logic` slot concludes `true`, this slot is executed. Mostly, a message is printed out in this slot, like, in the above example “Your blood pressure is too high”.
			
###Data slot
In this slot, variables may be initialized from external data.
Variables don’t have to be declared. You can just set them with the `:=` operator. But note that you should set variables before reading from them.
Variable specifiers are not case sensitive. They have to begin with a letter and may contain digits and underscores in the subsequent characters.

In the introductory example, the data slot contains the following read statement:

    HIV_rapid_test_result := read last {HIV rapid test result};

It is supposed to read a list of HIV rapid test results and take the last one of these values as denoted by the `last` operator.
Another example would be:

    (HIV_rapid_test_result, CD4_count_test_result) := 
        read last 3 {HIV rapid test result, CD4 count};
         

This example reads the last three values of each of the two different data rows HIV rapid test result and CD4 count. As you can see, multiple values may be assigned at once.

###Logic slot

In this slot, computations are done in order to make a decision.
If a `conclude true`; statement is executed during this section, the `action` slot is run in order to inform the user about the results of the MLM. Accordingly, on `conclude false`;, the `action` slot will not be executed.

In the sample MLM `ART_eligibility_in_patients_from_5_years_with_mild_HIV` it is being checked if the patient is HIV positive, has an asymptomatic to mild HIV disease a exceeds the common threshold, is aged 5 and above and CD4 count goes below threshold:

    if (ART_status = not_on_ART and HIV_rapid_test_result = positive and
      CD4_count_test_result <= CD4_count_threshold and 
      WHO_clinical_stage = asymptomatic_to_mild_HIV and
      age >= child_minimum_age) then
        CONCLUDE TRUE;
    else
        CONCLUDE FALSE;	
    endif

###Action slot

The `action` slot contains the actions that need to be taken if the conditions of the logic slot are met.
This could be:

* Printing a notification message on the screen
* Sending an e-mail
* Triggering an alarm
* etc…

In the introductory example, a message is printed to an application's dashboard.

    action:
      	write "Flag patient for ART" at dashboard; 
    ;;

The destination `dashboard` has been previously declared in the `data` slot. It could be an e-mail destination as well.

## CIG Editing in Eclipse

The following smart editing features may be useful:
* Use Outline panel to move between  a program's outline and editing windows
* CTRL + SPACE BAR to get an auto-completion suggestion
* CTRL + Click to jump between a sub-element and its parent definition
* Hover over an element to get a description over the element