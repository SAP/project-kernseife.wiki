Kernseife supports the new Level Concept and can tell you the level for each Development Object.
As the ABAP Language Version is part of that concept (as only ABAP Cloud Objects are considered Level A), we need to extract that information from the system.
For this we recommend creating a seperate ATC Check Variant with only the Kernseife Check enabled.
For this variant you need to enable the "Track Language Version" Option in the Check:
<img width="1292" height="394" alt="image" src="https://github.com/user-attachments/assets/699f9bc3-f3cc-47ee-8130-d12a7df2e4c5" />

After the ATC Check Run is complete you can then export the information using the CDS View ZKNSF_I_EXPORT via SE16N and export it as a CSV file. **Make sure to filter on the Run Id of the ATC Scheduled Run you used.**
> [!NOTE]
>If you want to see the information without using the BTP App, you can also use the CDS View ZKNSF_I_DEVELOPMENT_OBJECTS.

Open the "Monitor Import/Export" App and import the csv as Type "Findings Import".
Select the correct System where you ran the ATC Check.

Once the import is finished, you should be able to see the Development Objects in either the "Development Objects" App or the "Overview" App.