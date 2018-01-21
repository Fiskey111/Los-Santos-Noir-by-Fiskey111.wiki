## Description
CaseData.xml defines general features of a case. The file contains ID, full name, city in which the main event takes place, address and a list of IDs of stages which are defined in separate file.

## Structure

```xml
<?xml version="1.0" encoding="utf-8"?>
<CaseData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <ID>exampleCase</ID>
    <Name>Homicide on Fulton Ave</Name>
    <City>Los Santos</City>
    <Address>1200 Fulton Ave</Address>
    <Stages>
        <string>csi</string>
        <string>hospital</string>
    </Stages>
</CaseData>```