These following screenshots were taken with Eclipse Neon on Windows 10.

# 0. Preparation

The project to create plug-in for is [Protégé](https://github.com/protegeproject/protege), specifically protege-editor-owl project. It is supposed that it is downloaded, installed, and runs well already.

Find "protege-editor-owl" project in Project explorer tab, expand it and double click on "plugin.xml" item so overview page would be open. Switch the tab form "Overview" to "Extension Points" and click on “explanation” item in “All Extension Points” list.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/1.png)

Press “Open extension point schema” and choose “Definition” tab. In “Extension Point Elements” section expand “class” item and press on “value” item.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/2.png)

There is class name “org.protege.editor.owl.ui.explanation.ExplanationService” in “Attribute Details” section right of “Extends:” line. Copy it to the buffer. In the top menu of Eclipse, select Navigate > Open Type (or press Ctrl+Shift+T by default).

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/3.png)

Paste the line into first field under "Enter type name..." label. Then double click on first item in "Matching items" list in order to see the class definition.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/4.png)

Here it is possible to see the class we have to extend in order to create an extension.

# 1. Project creation

In the top menu of Eclipse, select File > New > Project. Choose Plug-in Project in Plug-in Development and click Next.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/5.png)

Type “my-explanation” in the text field right of “Project name” line. Other settings should be as on the screenshot below already. Click “Next”.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/6.png)

Make sure that all the settings are as on the screenshot below and click “Finish”.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/7.png)

You will see Overview page for your new project. Click on “Extensions” line in “Extension / Extension Point Content” and click “Yes” in “Extension pages hidden” dialog. On Extension tab, click on “Add” button in “All Extensions” section. 

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/8.png)

On the “New Extension” window enter “explanation” in the field right of “Extension Point filter” line. Uncheck “Show only extension points from the required plug-ins” checkbox. Choose “org.protege.editor.owl.explanation” item from the list and click “Finish”.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/9.png)

Click “No” in “New plug-in dependency” dialog because we need to add it to importing packages instead.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/9_1.png)

Choose Dependencies tab on the bottom of the page and click “Add” button in “Imported Packages” section.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/9_2.png)

Type “explanation” in the top text field, find org.protege.editor.owl.ui.explanation and click “Ok”.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/9_3.png)

Now there should be an “org.protege.editor.owl.explanation” item in “All Extensions” list on “Extensions” tab. Choose it and type “MyExplanationService” in "ID" field in Extension Details section. Expand it, click on first “(name)” item and change the name to “My Explanation Service” in the field right of “value” line in “Extension Elements Details” section.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/10.png)

# 2. Class Creation

In order to choose the value for “class” property of the extension we have to create appropriate one first. Expand “my-explanation” item in “Project Explorer” page and right click on “src” item. Choose New > Class and change its name to MyExplanationService in the corresponding field on the “New Java Class” window. Change the package name to some not empty value like "explanation".

Click on “Browse” item right of “Superclass” line and type “explanation” in the top text field in order to find “ExplanationService” class which we have to inherit. If there is no such a class in the list, save the changes to update project dependencies since this class is declared in org.protege.owl project (Ctrl+Shift+S by default). Choose it from the list and click “Ok”.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/11.png)

Make sure that other settings in “New Java Class” window are as on the screenshot below and click “Finish”.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/12.png)

# 3. Adding Dependencies

Since ExplanationService implements ProtegePluginInstance interface from protégé-editor-core project it is necessary to add a dependency to it.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/13.png)

Turn on project settings page back (or double click on plugin.xml above the “my-explanation” position in Project explorer tab). Choose Dependencies tab on the bottom of the page and click “Add” button in “Importing Packages” section.

Type “protege” in the top text field, find org.protege.editor.core.plugin and click “Ok”.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/15.png)

Return on Extensions tab, choose second “(class)” item under org.protege.editor.owl.explanation in All Extension Points list. In Extension Element Details click Browse on “value” line. Choose “MyExplanationService” and click Ok. Save the changes (Ctrl+Shift+S by default).

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/16.png)

# 4. Class Code

Open MyExplanationService.java (my-explanation -> src -> explanation -> MyExplanationService.java). Press Ctrl and click on “ExplanationService” to see the definition. Create method in MyExplanationService class for every abstract method in ExplanationService class like this.

    @Override
    public void initialise() throws Exception {
    }

    @Override
    public boolean hasExplanation(OWLAxiom axiom) {
        return true;
    }

    @Override
    public ExplanationResult explain(OWLAxiom entailment) {
        return null;
    }

    public void dispose() throws Exception {
    }

Since “explain” method returns object of ExplanationResult type we have to import the corresponding class.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/17.png)

Add this line to the very beginning of the file (or choose first option to solve the problem in error message pop-up box).

    import org.protege.editor.owl.ui.explanation.ExplanationResult;

Same with OWLAxiom class and the following line.

    import org.semanticweb.owlapi.model.OWLAxiom;

Since OWLAxiom is declared org.semanticweb.owlapi.model package we have to add a dependency to it. in Choose Dependencies tab on the bottom of the page again and click “Add” button in “Importing Packages” section.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/17_1.png)

Type “semanticweb” in the top text field, find org.semanticweb.owlapi.model and click “Ok”. There should be three packages in Imported Packages section now.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/17_2.png)

Save the changes (Ctrl+Shift+S by default).

The very last version of the code should be like on the screenshot below.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/18.png)

You have to see your project now in Search page after click on Find references line on Extension Points tab on protégé-editor-owl project settings page.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/19.png)

In the top menu of Eclipse, select Run > Run configurations. Right click on OSGi Framework – New, if you have no existing configuration.

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/20.png)

There should be your project line in Workspace section in the main list of “Bundles” tab. Click Run.

In the Protégé launched, open some ontology (like [pizza ontology](protege.stanford.edu/ontologies/pizza/pizza.owl)) by specify ontology file location with File – Open command.

In the top menu of Protégé, select Reasoner > Start reasoner. Click on Entities tab. Choose some concept; for example, expand owl:Thing, DomainConcept, Food, and Pizza and choose CheesyPizza. 

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/21.png)

Click on any ❔ sign right of concept descriptions (“Description: CeeseyPizza” in our case).

![](https://github.com/saarus72/imagesvalka/blob/master/plugins%20article/22.png)

If there is “My Explanation Service” among combobox items, everything works well.