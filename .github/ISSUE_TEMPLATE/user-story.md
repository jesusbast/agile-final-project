---
name: User Story
about: This template is for creating user stories
title: ''
labels: ''
assignees: ''

---

**As a** system administrator
 **I need** the ability to create a product in the catalog
 **So that** a product can be added to the catalog  
   
 ### Details and Assumptions
 * The administrator can get in contact with the stakeholder and product owner to fully know the specifications of which products should be created. No major issues should be expected on that end.
 
   
 ### Acceptance Criteria  
   
 ```gherkin
 Given I have created a product in the catalog
 When I refresh the catalog
 Then the product I created will be found inside the catalog
 ```
