<h2><span style="color: #172b4d;"> <span style="color: #172b4d;">App architecture</span> </span></h2><ul><li><span style="color: #172b4d;"> <span style="color: #172b4d;">Multi-module (one feature - one module)</span> </span></li><li><span style="color: #172b4d;"> <span style="color: #172b4d;">Clean (presentation, domain and data layers)</span> </span></li><li><span style="color: #172b4d;"> <span style="color: #172b4d;">MVVM</span> </span></li><li><span style="color: #172b4d;"> <span style="color: #172b4d;">Jetpack Compose (one activity with many composables)</span> </span></li></ul><h2 class="auto-cursor-target">Module dependency diagram</h2>

![image](https://github.com/AnimealProject/animeal_android/assets/83027107/2f64798b-04a5-4183-9c70-2535c9c5023a)
<h2>Naming</h2>

|Branch| feature\|bugfix/ISSUE-ID_Ticket_name (E.g. feature/EPMEDU-953_Create_Thank_you_page) |
| ------------- | ------------- |
| First commit:  | [ISSUE ID]: Ticket name (E.g. [EPMEDU-953]: Create Thank you page )  |
| Additional commits:  | Commit description (E.g. Fix detekt)
[ISSUE ID]: Ticket name (E.g. [EPMEDU-953]: Create "Thank you" page )  |

<h2>Work environment setup</h2><ol><li>Clone the <a href="https://github.com/AnimealProject/animeal_android">r</a><a href="https://github.com/AnimealProject/animeal_android">epository</a>.</li><li><p>Copy <a style="text-decoration: none;" href="https://github.com/AnimealProject/android-keystore/blob/main/google-services.json">google-services.json</a> into <code>app</code> folder.</p></li><li><p>Copy <a style="text-decoration: none;" href="https://github.com/AnimealProject/android-keystore/blob/main/local.properties">MapBox keys</a> into <code>local.properties</code> file.</p></li><li><p>Copy <a href="https://github.com/AnimealProject/android-keystore/tree/main/amplify-keys/dev/raw">Amplify configs for dev env</a><span> </span>into <code>app/src/dev/res/raw</code> folder.</p></li><li>(OPTIONAL) Copy <a href="https://github.com/AnimealProject/android-keystore/tree/main/amplify-keys/qa/raw">Amplify configs for QA env</a><span> </span>into <code>app/src/qa/res/raw</code> folder.</li><li>(OPTIONAL) Copy <a href="https://github.com/AnimealProject/android-keystore/tree/main/amplify-keys/prod/raw">Amplify configs for prod env</a><span> </span>into <code>app/src/prod/res/raw</code> folder.</li></ol><h2>Git Flow</h2><ol><li>Create a new branch.</li><li>Commit your changes.</li><li>Create a pull request to merge the <strong>Develop</strong> branch.</li><li>Apply <code>Ready for review</code> or <code>In Progress</code> label depending on the PR state.</li><li>Fix comments, but resolve them only if they are minor.</li><li>Apply <code>Ready to merge</code> label when you get 1 approval and all comments are resolved.</li></ol><p><br /></p>App architecture
Multi-module (one feature - one module)
Clean (presentation, domain and data layers)
MVVM
Jetpack Compose (one activity with many composables)
Module dependency diagram
Naming
Branch	

feature|bugfix/ISSUE-ID_Ticket_name (E.g. feature/EPMEDU-953_Create_Thank_you_page)


Commit	

First commit: [ISSUE ID]: Ticket name (E.g. [EPMEDU-953]: Create Thank you page ), 

Additional commits: Commit description (E.g. Fix detekt)


PR	[ISSUE ID]: Ticket name (E.g. [EPMEDU-953]: Create "Thank you" page )
Work environment setup
Clone the [r](https://github.com/AnimealProject/animeal_android)[epository](https://github.com/AnimealProject/animeal_android).

Copy [google-services.json](https://github.com/AnimealProject/android-keystore/blob/main/google-services.json) into app folder.

Copy [MapBox keys](https://github.com/AnimealProject/android-keystore/blob/main/local.properties) into local.properties file.

Copy [Amplify configs for dev env](https://github.com/AnimealProject/android-keystore/tree/main/amplify-keys/dev/raw) into app/src/dev/res/raw folder.

(OPTIONAL) Copy [Amplify configs for QA env](https://github.com/AnimealProject/android-keystore/tree/main/amplify-keys/qa/raw) into app/src/qa/res/raw folder.
(OPTIONAL) Copy [Amplify configs for prod env](https://github.com/AnimealProject/android-keystore/tree/main/amplify-keys/prod/raw) into app/src/prod/res/raw folder.
Git Flow
Create a new branch.
Commit your changes.
Create a pull request to merge the Develop branch.
Apply Ready for review or In Progress label depending on the PR state.
Fix comments, but resolve them only if they are minor.
Apply Ready to merge label when you get 1 approval and all comments are resolved.