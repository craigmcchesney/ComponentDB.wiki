This example is for the cable design domain, where I wanted to change the standard "Add" button on the list view to be a menu with 3 options.  Here is what I had to do:

itemDomainCableDesign/private/itemDomainCableDesignListActionButtons.xhtml: Created new file and defined "listAddButton".  That section includes a p:menuButtom with the 3 p:menuitems, and looks like this:

<pre>
<ui:composition xmlns="http://www.w3.org/1999/xhtml"
                xmlns:ui="http://java.sun.com/jsf/facelets"
                xmlns:p="http://primefaces.org/ui"
                template="../../item/private/templates/itemListActionButtonsTemplate.xhtml"
                xmlns:f="http://xmlns.jcp.org/jsf/core">
    
    <ui:define name="listAddButton">
        
        <p:menuButton value="Add"
                   icon="ui-icon-plus"
                   styleClass="actionButtonLeft">
            <p:menuitem value="Cable"
                        icon="ui-icon-cable-design"
                        url="#{request.contextPath}/views/itemDomainCableDesign/create"
                        styleClass="actionButtonLeft">
            </p:menuitem>
            <p:menuitem value="Circuit"
                        icon="ui-icon-cable-design"
                        url="#{request.contextPath}/views/itemDomainCableDesign/createCircuit"
                        styleClass="actionButtonLeft">
            </p:menuitem>
            <p:menuitem value="Bundle"
                        icon="ui-icon-cable-design"
                        url="#{request.contextPath}/views/itemDomainCableDesign/createBundle"
                        styleClass="actionButtonLeft">
            </p:menuitem>
        </p:menuButton>
        
    </ui:define>           

</ui:composition>
</pre>

itemDomainCableDesign/list.xhtml: defined "listActionButtons" to include the new list action buttons file shown above as shown below:

<pre>
    <ui:define name="listActionButtons">
        <ui:include src="private/itemDomainCableDesignListActionButtons.xhtml"/>
    </ui:define>
</pre>
