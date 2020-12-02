(a) For Look and Feel Refer Image:

https://drive.google.com/file/d/1zaESBPHsoYOWG6FlEUekOq_pjCGGiAG9/view?usp=sharing

_**Noteable Features:**_

1. Mix of White and Blue / Grey Highlight in alternate rows 

2. No Column borders / separators and no row borders 

3. White Background

(b) For Content / TradeBull - Alerts Actual UX Refer Image:

https://drive.google.com/file/d/1oZBw4FDYZ02nTlWzTStx_z0ZcEW8-5UM/view?usp=sharing

_**Noteable Features:**_

1. Top left corner inside chart-ink page ,an info Icon (i). 

    -> On hover: WebHook URL
    
    -> On click : Actual WebHook URL

2. On Top of the Table, there will be three icons in the same order as in the mock-up.
   
    Note : {On Hover Text to be taken care} for all the icons 

    -> Disable All Icon - To disable all the alerts with a confirmation dialog {Standard Confirmation Dialog} 

    -> Delete All Alerts - To delete all the alerts with a confirmation dialog {Standard Confirmation Dialog}

    -> Plus Icon - To Add A New Chart Ink Alert 

3. Table {Headers are : S.No |  Alert Name | Transaction Type | Profit(%) | Loss(%) | Quantity | Status | Actions 

    ->  S.No shall be sequential 1....10 | Current product limitation is 10 alerts | Free tier only 1 alert 

    ->  Type - Buy / Sell

    ->  Profit & Loss %age - {Amit to comment}

    ->  Status should be a switch Green / Red - Green is enabled ; Red is disabled 

    ->  Actions is _**three dots**_ {vertical / horizontal} based on the icon availability and how each looks on the real UI 

    ->  The {...} should be clickable and should be noticeable on the UI and should appear as clickable 

    ->  On click of {...} a small pop-up shall appear like 
e.g. 1 https://drive.google.com/file/d/1plzauLWeaD_ejz_R9Bxe7pqhst9sTqWT/view?usp=sharing
and
e.g. 2 https://drive.google.com/file/d/1mkIy-SCRl0FUg1yaxoziro2JaVeg4ZFC/view?usp=sharing

    ->  The options available in the above pop-up will be. {Edit & Delete}. This has room for any future Actions like {share , export, etc.}

    ->  Click on Delete should send a REST API call for individual DELETE 

    ->  Click on Edit should open a small pop-up.The location of the pop-up can be either 

            -> https://drive.google.com/file/d/1iDZvvOZhyhlQU7PqGH8plBj9TU3jVnG2/view?usp=sharing 
               On the side not hiding the main table OR in the middle of the screen over the table 

            ->  When the pop-up is shown | clicking outside should not have any impact.

            -> The pop up will be the same for Add and Edit 

            -> The pop up should not contain the Enable / Disable switch button.

            -> Refer to this image for add/delete pop-up: https://drive.google.com/file/d/10KBi1qu5R1Deba4dhF7Xi6KBocID5f9B/view?usp=sharing

            -> Add / Delete popup will have save / cancel buttons. and an optional cross button to close window

            ->  If close icon is there -> it should have same behaviour as cancel

            ->  Cancel may or may not have a confirmation.

            -> Save should send a backend API call for add / update respectively.

    ->  Every columns should have a feature to sort on that column in future as per availability. As of today sort should be provided 

        on alert name and Type.





