## Description
A report contains information from coroner, medical examiner, evidence analysis etc. Definitions of those entities contain ReportID entry which refers to one of the reports defined in ReportsData.xml. In-game reports can be read via terminal when they are unlocked by player's action (talking to a coroner, ME, receiving a requested evidence analysis). You can use `{n}` to put a new line.
## Structure
```xml
<?xml version="1.0" encoding="utf-8"?>
<ArrayOfReportData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">

    <ReportData>
        <ID>report_EMS</ID>
	<Title>Medical report</Title>
	<Text>This report was made on request of LSPD.{n}A black male body in her early 30s was discovered{n}on pavement, Davis Ave, LS.{n}An examiation was made by by Cristopher Ward (87453), LSFD.{n}The body presented no signs of life on arrival.{n}Livor mortis was not present.{n}Physical examination revealed multiple{n}gun shot wounds to torso and stomach.{n}Due to this fact ALS was not performed.</Text>
    </ReportData>

</ArrayOfReportData>
```