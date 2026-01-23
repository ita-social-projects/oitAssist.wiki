## CheckStyle
**If you use IntelliJ IDEA follow the steps:**
1. Download Checkstyle plugin, the latest version, for your IDE. Go to - Other Settings/Checkstyle. Click on add configuration File → Browse → and choose configuration file in root of project - checkstyle.xml → OK. Also add a description for this Checkstyle file, e.g. "OITAssist".

Click to activate this Configuration File → Apply.

2. Go to Editor → Code Style → Choose Scheme: Default → Settings → Restore Defaults → Dublicate → Set the name(e.g OITAssist) → Settings → Import Scheme → CheckStyle Configuration → and choose configuration file in root of project - checkstyle.xml → OK → Apply. If you did everything right, you can use hotkeys as Ctrl + Alt + L - for Formatting code, and Ctrl + Alt + O - for Optimizing imports.

3. Set running checkstyle before building, if for running project you use grafic interface of IDE(green RUN button on top of IDE)

Go to Edit Configurations... of running project → OitAssistApplication → Menu on bottom of settings("Before launch") → Plus → "Run Maven Goal" → Comand line : checkstyle:check → OK → OK

Also if you just want to check the project you can use command: mvn checkstyle:check

IMPORTANT! Always before creating PR to dev check project with checkstyle by running project or executing command: mvn checkstyle:check


***


**P.S If imports have wrong order after formatting, check in IDE Settings → Editor → Java → Imports → Import Layout, and check there order of imports, it should be like this:**

* "import static all others imports",
* "blank line",
* "import all others imports"

If your comments symbols "//" plased at first column of line, and our checkstyle is not OK with that than go to: Settings → Code Style → Java → Code Generation → and remove mark at "Line comment at first column".

## Formatter
**If you use IntelliJ IDEA follow the steps:**
1. Import formatter configuration into IntelliJ IDEA, go to: Settings → Editor → Code Style → Java → Click ⚙️ (Scheme settings) → Import Scheme → Eclipse XML Profile → Browse and choose configuration file in root of project - formatter.xml → OK. Duplicate the current scheme and set the name, e.g. OITAssist, then Apply. If everything is configured correctly, you can use hotkey: Ctrl + Alt + L - for formatting code and the result will be identical to Maven formatter output.
