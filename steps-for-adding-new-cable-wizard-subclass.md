Here are the steps for adding a new cable wizard subclass, using the BundleWizard as an example.

> BundleWizard.java: Created new class following pattern of CircuitWizard.java.

> ItemDomainMachineDesignController.java: Added member variable “displayAddCableBundlePanel”.  Added code to reset() for the new variable.  Added getter method for new variable.  Added new method “prepareWizardBundle()” following pattern of prepareWizardCircuit().

> addCableSubMenu.xhtml: Added menu item for cable bundle following pattern for cable circuit.

> itemDomainMachineDesignDualColumnListViewAddCablePanel.xhtml: Added new block for displayAddCableBundlePanel.

> itemDomainMachineDesignDualColumnListViewAddCableBundlePanel.xhtml: Added as new file starting with copy of the add cable bundle panel.

> itemDomainMachineDesignDualPanelListViewPanelGrid.xhtml: Added include for new cable bundle panel.

> bundleWizard.xhtml: Created new file as copy of circuitWizard.xhtml.
