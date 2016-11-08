#Basics

This wiki page covers some of the features of Language A, a domain-specific language (DSL) for modelling computer-interpretable guidelines (CIGs).

## Sample CIG in Language A
    /* Patient not on ART */	
    Condition not_on_ART:
        'On ART' is No
	
    /* Positive rapid HIV test result */
    Condition positive_rapid_HIV_test:
	    'HIV rapid test result' is positive
		
    /* Minimum age of children and adults */	
    Condition child_from_5_years:
	    age >= 5 years

    /* CD4 count threshold for adults */	
    Condition adult_CD4_count_threshold:
	    'CD4 count' <= 350 'cells/mm3'	

    /* Asymptomatic to mild HIV clinical stage */	
    Condition asymptomatic_to_mild_HIV:
	    'WHO clinical stage' is 'WHO stage 1/2'	

    /* Advanced to severe HIV clinical stage */	
    Condition advanced_to_severe_HIV:
	    'WHO clinical stage' is 'WHO stage 3/4'	

    /* Flag as eligible for ART */
    Action flag_eligible_for_ART:
      "Flag patient for" "ART"

    /* Recommendation for determining ART eligibility in children and adults aged
     * 5 and above with asymptomatic to mild HIV disease
     */
    Recommendation ART_eligibility_in_patients_from_5_years_with_mild_HIV:
	    Conditions not_on_ART, child_from_5_years, positive_rapid_HIV_test, 
		    adult_CD4_count_threshold, asymptomatic_to_mild_HIV
	    Actions flag_eligible_for_ART			
	
    /* Recommendation for determining ART eligibility in children and adults aged 
     * 5 years and above with advanced to severe HIV disease
     */
    Recommendation ART_eligibility_in_patients_from_5_years_with_severe_HIV:
	    Conditions not_on_ART, positive_rapid_HIV_test, advanced_to_severe_HIV,
     		child_from_5_years 
	    Actions flag_eligible_for_ART			
	
## Language A CIG Structure
A CIG in Language A consists of three parts or types of language constructs namely: _Condition_, _Action_ and _Recommendation_. These language constructs form the top level structure of a CIG.

###Condition

A `Condition` specifies a how a particular decision variable and its related values are linked to depict a condition that can be used in particular guideline recommendation. The syntax for a `Condition` is given below:

    Condition [Name]:
        [Variable = STRING|Name] [Relator = >|>=|<|<=|=|is]
        [Value = NUMBER|STRING|Name] [Unit = STRING|Name]

A Condition construct begins with the `Condition` keyword followed by the name of the condition. A colon follows right after the name of the condition. After the colon, the `Decision Variable`, `Relator`, `Variable Value` and optional `Unit` for the `Condition` are specified in that order of sequence. For example, a `Condition` to depict age of a child or adult from 5 years from the example was specified as follows:

    Condition child_from_5_years:
        age >= 5 years

###Action

An `Action` specifies the recommended action to be taken when a set of conditions are met in particular guideline recommendation. The syntax for an `Action` is given below:

    Action [Name]:
        [Verb = STRING|Name] [Verb Complement = STRING|Name]

An Action begins with the keyword `Action` followed by the name of the construct. A colon follows right after the name of the construct. Immediately following the colon, the `Action Verb` and `Verb Complement` for the `Action` are specified in that order of sequence. For example, an `Action` to flag patient as eligible for Antiretroviral therapy (ART) from the example was specified as follows:

    Action flag_eligible_for_ART:
        "Flag patient for" "ART"

###Recommendation

A `Recommendation` specifies a particular recommendation within a guideline. The syntax for a `Recomendation` is given below:

    Recommendation [Name]:
        Conditions [Condition], ...
        Actions [Action], ...

A `Recommendation` begins with the Recommendation keyword followed by the name of the construct. A colon follows the name of the construct. After the colon, The `Conditions` keyword is specified and it is followed by comma separated names of Conditions. After the comma separated list of names of Conditions, the `Actions` keyword is specified and it is followed by a comma separated list of names of Actions. For example, the Recommendation for flagging HIV positive patients that are not on ART and have severe HIV disease as eligible for ART was specified as follows:

    Recommendation ART_eligibility_in_patients_from_5_years_with_severe_HIV:
	    Conditions not_on_ART, positive_rapid_HIV_test, advanced_to_severe_HIV,
     		child_from_5_years 
	    Actions flag_eligible_for_ART			

## CIG Editing in Eclipse

The following smart editing features may be useful:
* Use Outline panel to move between  a program's outline and editing windows
* CTRL + SPACE BAR to get an auto-completion suggestion
* CTRL + Click to jump between a sub-element and its parent definition
* Hover over an element to get a description over the element