# Documentation
* [Javadocs](https://jitpack.io/com/github/yL3oft/zHomes/latest/javadoc/)
# Dependency
For Maven users, you can add the API dependency like this:
```
<repositories>
  <!-- Jitpack Repository -->
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependencies>
  <!-- zHomes Dependency -->
  <dependency>
    <groupId>com.github.yL3oft</groupId>
    <artifactId>zHomes</artifactId>
    <version>1.3.5</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```
For Gradle users, you can add the API dependency like this:
```
dependencyResolutionManagement {
	repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
	repositories {
		mavenCentral()
		maven { url 'https://jitpack.io' }
	}
}

dependencies {
	implementation 'com.github.yL3oft:zHomes:1.3.5'
}
```