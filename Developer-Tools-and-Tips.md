# How to find test failure from the ci log

Download the raw log
Open in an editor such as intellij:

Use the reg expression
```
 > \w* FAILED
```

E.g.

azkaban.execapp.event.JobCallbackRequestMakerTest > simulateNotOKStatusCodeTest FAILED


# Run unit tests in Intellij

You can run and debug unit tests directly in Intellij.

Some unit tests e.g. the tests that rely on the test files in the test module, require the working directory to be set to the module directory. 

To make it easier, you may set the default junit working directory to the %MODULE_WORKING_DIR%.
See [this article](https://intellij-support.jetbrains.com/hc/en-us/community/posts/206245939-How-can-I-set-defaults-for-test-configurations-) for instructions.

# Use Intellij live template to create a slf4j logger

    private static final Logger logger = LoggerFactory.getLogger($CLASS_NAME$.class);$END$

see [the intellij live template help](https://www.jetbrains.com/help/idea/live-templates.html)

# Use intellij to create and update copyright automatically

See the [intellij copyright profile help](https://www.jetbrains.com/help/idea/copyright-profiles.html)

Here is the text to use:

    Copyright $today.year LinkedIn Corp.

    Licensed under the Apache License, Version 2.0 (the "License"); you may not
    use this file except in compliance with the License. You may obtain a copy of
    the License at

    http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
    WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
    License for the specific language governing permissions and limitations under
    the License.

Select the "Update copyright" checkbox in the commit changes dialog box.![Screenshot of the commit dialog](https://github.com/azkaban/azkaban-images/blob/master/Update-copyright-Intelllij-Commit-Dialog-box.png)