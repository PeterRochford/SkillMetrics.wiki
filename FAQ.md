# Frequently Asked Questions

Q1. Why does the Skill Metrics package not appear when I run Python from within Eclipse? I get the following error:

Traceback (most recent call last):

  File "C:\Users\rochfordp\workspace\SkillMetrics\Examples\target1.py", line 40, in <module>

    import skill_metrics as sm

ImportError: No module named skill_metrics

A1. Check that the Eclipse configuration for Python Interpreters includes the directory within which packages are installed. For MacOS, the Skill Metrics package is installed in /Library/Frameworks/Python.Frameworks/Versions/2.7/lib/python2.7/site-packages. Alternatively, if you have downloaded the complete directory tree from GitHub you will need to include the root folder in the PYTHONPATH, e.g. /${PROJECT_DIR_NAME}. Instructions are given below for Eclipse Neon.2 Release (4.6.2).

_PIP Package Installation_

To make the change for a pip package installation in MacOS, perform the following steps:

1. Open the Eclipse properties: Eclipse -> Preferences...
2. In the Preferences window, open the PyDev drop down list (>PyDev) in the left hand panel.
3. Open the Interpreters drop down list under PyDev (>Interpreters).
4. Select Python Interpreter.
5. The lower panel will now display the System PYTHONPATH. Select the New Folder button, navigate to the folder containing the Skill Metrics package, and open it.
6. The latest selected folder will now appear at the bottom of the panel.
7. Click the OK button.

The SkillMetrics package should now be found by the calling Python script.

_Source Folder Installation_

To make this change for a source folder installation in MacOS or Windows, perform the following steps:

1. Select the top level folder in the Navigator or PyDev Package Explorer panel.
2. Right click to pull up the context menu and select Properties. This will open the Properties window.
3. Select PyDev - PYTHONPATH and then the "Source Folders" tab menu.
4. Click on the "Add source folder" button on the right side, navigate to the folder containing the Skill Metrics package (e.g. SkillMetrics), and open it.
5. The latest selected folder will now appear at the bottom of the panel.
6. Click the OK button.

The SkillMetrics package should now be found by the calling Python script.
