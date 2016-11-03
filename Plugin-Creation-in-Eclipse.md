These following screenshots were taken with Eclipse Neon on Windows 10.

# 0. Preparation

The project to create plug-in for is [Protégé](https://github.com/protegeproject/protege), specifically protege-editor-owl project. It is supposed that it is downloaded, installed, and runs well already.

Find "protege-editor-owl" project in Project explorer tab, expand it and double click on "plugin.xml" item. Overview page would be open. Switch the tab form "Overview" to "Extension Points" and click on “explanation” item in “All Extension Points” list.

Скриншот 2016-10-22 18.19.13

Press “Open extension point schema” and choose “Definition” tab.

Скриншот 2016-10-24 16.01.30

In “Extension Point Elements” section expand “class” item and press on “value” item.

There is class name “org.protege.editor.owl.ui.explanation.ExplanationService” in “Attribute Details” section right of “Extends:” line. Copy it to the buffer.

In the top menu of Eclipse, select Navigate > Open Type (or press Ctrl+Shift+T by default). If class name is in the buffer, first line in "Matching items" list should already be what you do need. Otherwise paste the line into first field under "Enter type name..." label. Than double click on first item in the bottom list.

Скриншот 2016-10-25 12.25.32

Here it is possible to see what is the class we have to extend in order to create an extension.

# 1. Project creation

Right click – New – Project

Choose Plug0in Project in Plug-in Development and click Next

screens

Finish

Click on Extensions

Agree

Add

Screens

MyExplanationService if there is no such a class in list, save the changes to update project dependencies since the class is declared in org.protege.owl project

Since ExplanationService implements ProtegePluginInstance interface from protégé-editor-core project one is necessary to add dependency to it

Turn on project settings page back (or double click on plugin.xml above the “my-explanation” position in Project explorer tab)

Choose Dependencies tab on the bottom of the page and click “Add” button in “Required Plug-ins” section.

Find org.protege.editor.core.application and click “Ok”.

Return on Extensions tab, choose second “(class)” item under org.protege.editor.owl.explanation in All Extension Points list

In Extension Element Details click Browse on “value” line.

Choose “MyExplanationService” and click Ok.

Open MyExplanationService.java (my-explanation -> src -> (default package) -> MyExplanationService.java). Press Ctrl and click on “ExplanationService” to see the definition. Create method in MyExplanationService class for every abstract method in ExplanationService class like this.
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

Since “explain” method returns object of ExplanationResult type we have to import corresponding class. Add this line to the very beginning of the file (or choose first option to solve the problem in error message pop-up box).

import org.protege.editor.owl.ui.explanation.ExplanationResult;

Same with OWLAxiom class and import org.semanticweb.owlapi.model.OWLAxiom; line.

You have to see your project now in Search page after click on Find references line on Extension Points tab on protégé-editor-owl project settings page.

Run – Run confogurations

Right click on OSGi Framework – New, if you have no existing configuration.

There should be your project line in Workspace section. Click Run.

Open some ontology (example pizza ontology could be downloaded from !!!) by specify ontology file location with File – Open command.

Click Reasoner – Start reasoner.

Click on Entities tab

Expand owl:Thing, DomainConcept, Food, Pizza and choose CheesyPizza.

Click on any (?) sign right of concept descriptions.

If there is “My Explanation Service” among combobox items, everything works well.
