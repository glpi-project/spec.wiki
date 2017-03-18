GOAL : Change SLA Management / add OLA object

# Current SLAs in GLPI
Current Scheme of SLA Operation:

![](https://github.com/glpi-project/spec/blob/master/screenshots/SLA.PNG)


# Changing the functioning of SLAs

## 1. SLM
The object that was previously named SLA will be renamed SLM (Service Level Management)
This object will contain two sub-objects SLA and OLA.

Diagram showing the new functioning: 

![](https://github.com/glpi-project/spec/blob/master/screenshots/SLM.png)

### 2. SLA
This object is formerly SLT, so it will be renamed.

### 3. OLA
The internal time is recalculated when assigning the OLA

New interface with the addition of OLA management: 

![](https://github.com/glpi-project/spec/blob/master/screenshots/OLA_EN.png)


# Ticket interface
In the ticket interface, a new line is added to include support times and internal resolution.

![](https://github.com/glpi-project/spec/blob/master/screenshots/Ticket_EN.png)

# Change in database

**glpi_slas** renamed to **glpi_slms**.

**glpi_slts** : Adding the fields **slm_type** to tag the type SLA or OLA
 
Question: What name for table glpi_slts?