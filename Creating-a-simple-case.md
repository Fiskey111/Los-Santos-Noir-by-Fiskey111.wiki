# Basics
You should start creating a case with a plan what stages it will be composed from and how each stage should look like. With such a vision you can open your favorite text editor and start working.

## Creating a plan
We want to create a simple homicide case with only two stages: CSI and medical examiner office. Each of those requires some resources we need to create:
1. CSI:
 * coordinates for a victim, first officer, witness, evidence, scene elements (vehicles, other cops etc.), EMS and coroner dispatch locations,
 * dialog with the first officer, EMS and coroner,
 * interrogation for a witness,
 * reports for EMS and coroner.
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
## Reports
Reports are documents produced by services like EMS and coroner. You might review them via a terminal at the station house.

## Scene
A scene contains all background elements like vehicles, peds, objects which does not play any active role in your case. When defining a scene object you might customize it's properties.

## Composing a complete stage definition
When you have all components prepared you may create a stage definition.
```
<?xml version="1.0" encoding="utf-8"?>
<ArrayOfStageData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">

  <!--CSI======================================================-->
  <StageData>
    <ID>csi</ID>
    <StageType>CSI</StageType>
    <Name>Crime scene</Name>
    <SceneID>scene_csi</SceneID>
	
    <DelayMinSeconds>11</DelayMinSeconds>
    <DelayMaxSeconds>12</DelayMaxSeconds>

    <CallNotification>
	    <TextureDic>3dtextures</TextureDic>
	    <TextureName>mpgroundlogo_cops</TextureName>
	    <Title>New call!</Title>
	    <Subtitle>Crastenburg Hotel</Subtitle>
	    <Text>Respond to person shot, ~y~Crastenburg Hotel~s~. Press ~y~Y~s~ to accept the call.</Text>
    </CallNotification>

    <CallAreaRadius>80</CallAreaRadius>
    
    <CallBlip>
      <Radius>100</Radius>
      <Color>Yellow</Color>
        <Position>
          <X>444.238831</X>
          <Y>255.1352</Y>
          <Z>103.209763</Z>
	</Position>
    </CallBlip>
    
    <CallPosition>
     <X>444.238831</X>
          <Y>255.1352</Y>
          <Z>103.209763</Z>
    </CallPosition>
    
    <PlaySoundClosingIn>true</PlaySoundClosingIn>
	
	<Resources>	
		<ResourceData>
			<Name>csi_victim</Name>
			<ResType>DeadBodyData</ResType>
			<ID>vic_1</ID>
		</ResourceData>

		<ResourceData>
			<Name>csi_first_officer</Name>
			<ResType>FirstOfficerData</ResType>
			<ID>officer_1</ID>
		</ResourceData>

		<ResourceData>
			<Name>csi_coroner</Name>
			<ResType>CoronerData</ResType>
			<ID>coroner</ID>
        </ResourceData>

		<ResourceData>
			<Name>csi_ems</Name>
			<ResType>EMSData</ResType>
			<ID>ems_1</ID>
        </ResourceData>
		
		<ResourceData>
        <Name></Name>
		<ResType>ObjectData</ResType>
        <ID>csi_gun</ID>
      </ResourceData>
	  
	</Resources>
    <NextScripts>
      <Set>
        <string>boss_cityhall</string>
      </Set>
    </NextScripts>
    
  </StageData>
</ArrayOfStageData>
```
## Creating a case definition
A case definition contains basic data of a case.
```
<?xml version="1.0" encoding="utf-8"?>
<CaseData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <ID>demoCase</ID>
    <Name>A simple demo case</Name>
	<City>Los Santos</City>
	<Address></Address>
    <Stages>
        <string>csi</string>
        <string>me</string>
    </Stages>
</CaseData>
```