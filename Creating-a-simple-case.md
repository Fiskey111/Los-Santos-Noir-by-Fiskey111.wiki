# Basics
You should start creating a case with a plan what stages it will be composed from and how each stage should look like. With such a vision you can open your favorite text editor and start working.

## Creating a plan
We want to create a simple homicide case with only two stages: CSI and medical examiner office. Each of those requires some resources we need to create:
1. CSI:
 * coordinates for a victim, first officer, witness, evidence, scene elements (vehicles, other cops etc.), EMS and coroner dispatch locations,
 * dialog with the first officer, EMS and coroner,
 * interrogation for a witness.
2.  ME:
 * dialog with a medical examiner.


## Collecting coordinates
You might use CoordSaverV to collect coords for your new case.

## Writing dialogs and interrogations
Dialogs and interrogations play key-role in creating an attractive story. Make sure your texts explain necessary aspects of your case to a player and, in the same time, leave some space for investigative activities. Technical details are the simplest part.
### Dialogs
```
<?xml version="1.0" encoding="utf-8"?>
<ArrayOfDialogData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <DialogData>
    <ID>dial_officer_1</ID>
    <Dialog>
      <string>[You] Steve, what we got?</string>
      <string>[1st Officer] This one is gonna be big...</string>
      <string>...</string>
//and so on
    </Dialog>
  </DialogData>
</ArrayOfDialogData>
```
### Interrogations
Writing an interrogation is a little bit harder as you have to prepare a couple of different dialog lines for every question plus to define which answer is considered correct. Our interrogation system is inspired by LA Noir.
```
<?xml version="1.0" encoding="utf-8"?>
<ArrayOfInterrogationData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
	<InterrogationData>
		<ID>inter_diplomat</ID>
		<Lines>
			<!--1ST-->
			<InterrogationLineData>
				<Question>
					<string></string>
				</Question>
				<Answer>
					<string></string>
				</Answer>

				<CorrectAnswer>Truth</CorrectAnswer>
				
				<PlayerResponseTruth>
					<string></string>
				</PlayerResponseTruth>
				<InterrogeeReactionTruth>
					<string></string>
				</InterrogeeReactionTruth>
				
				<PlayerResponseDoubt>
					<string></string>
				</PlayerResponseDoubt>
				<InterrogeeReactionDoubt>
					<string></string>
				</InterrogeeReactionDoubt>
				
				<PlayerResponseLie>
					<string></string>
				</PlayerResponseLie>
				<InterrogeeReactionLie>
					<string></string>
				</InterrogeeReactionLie>
	</InterrogationLineData>
</ArrayOfInterrogationData>
```