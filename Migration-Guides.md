# 2024.2

* Add new Maven repository to the Gradle file: `maven { url = "https://download.jetbrains.com/teamcity-repository" }`
* Remove `@JUnit5StarterAssistant` annotation. All functionality was migrated to [JUnit5 Listeners](https://github.com/JetBrains/intellij-ide-starter/blob/master/intellij.tools.ide.starter.junit5/resources/META-INF/services/org.junit.platform.launcher.TestExecutionListener)
* Add new Gradle dependency: `testImplementation 'org.junit.platform:junit-platform-launcher:1.10.2'`