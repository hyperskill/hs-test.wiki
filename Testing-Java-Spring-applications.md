### In brief

In our Java testing library there is a possibility to test web backend applications based on Spring library. Testing web backend applications written in Python (for example, using Django) is not yet fully supported.

**Note**: At the moment, for checking Spring applications on web interface, Hyperskill runs `hs-test v7.1` but some features decsribed below may require newer version of `hs-test`, in this case it will be mentioned specifically. If you are developing tests for problems that meant to be run on Hyperskill web interface it is required to use `v7.1` instead of `release-SNAPSHOT` version of `hs-test` in the root `build.gradle`. This version will be updated here as soon as it will be updated on Hyperskill.

### Spring tests

The most convenient way to write Spring tests is to use dynamic tests. However, you're not going to start any programs, Spring server will be running all the time while all tests are executed. Dynamic tests will allow you to execute requests in a way that each request will be treated as a separate test.

### Setup Spring Boot template

We'll start from the end of the [regular Java project setup](https://github.com/hyperskill/hs-test/wiki/Initial-setup-for-Java,-Kotlin,-Scala).

Your setup so far should look like this:

<img src="https://sun2-4.userapi.com/Nc-DfBFP9X-gFqdXgSCZ7yiCUTsytrSCYSZVBA/a75R4hXct_o.jpg" width="700">

Every Spring application should contain its own dependencies in a separate `build.grale` file at the root of every stage. 

Here its possible content (**Note**: currently, this is all the dependencies installed for web testing Spring applications on Hyperskill. You may use all of them or part of them, but no more if you are writing tests to be graded in web interface. Contact Hyperksill so we can add other useful dependencies)
```
plugins {
    id 'java'
    id 'org.springframework.boot' version '2.3.1.RELEASE'
    id 'io.spring.dependency-management' version '1.0.9.RELEASE'
}

sourceCompatibility = 11

repositories {
    mavenCentral()
}

sourceSets.main.resources.srcDirs = ["resources"]

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'org.springframework.boot:spring-boot-starter-web'
}
```

Also, you should create a `resources/application.properties` file and set up a port `8889` and open external shutdown possibility via actuator, so tests can shut down Spring application externally. Use the following lines (you can add other lines, but these ones should be here):
```
server.port=8889
management.endpoints.web.exposure.include=*
management.endpoint.shutdown.enabled=true
```

Now your setup may look like follows:

<img src="https://sun9-75.userapi.com/i_1Kv4sr2RJpsG9tjpy9XIQpEiniQp5WwA329w/ptsU4qEDdGI.jpg" width="700">

If you see the addition `(excluded)` near your files, you should right-click on the file and select `Course Creator -> Include into Task`

<img src="https://sun9-3.userapi.com/4dVM5WTvUpY4ncoLzBnC8UYHVcJP62hicIRaxQ/ia5E27tnz20.jpg" width="700">

**Note**: On Hyperskill's web interface, only a single file can be shown, so you should mark files that users shouldn't change as hidden. Normally, in a regular project, only tests are hidden but keeping in mind that users should solve this problem via web interface you should leave only one file as visible. So, tests, `build.gradle`, `application.properties` and all except one Java sources should be hidden. You can hide files right-clicking and selecting `Course Creator -> Hide from Learner`

<img src="https://sun2-4.userapi.com/P4_M8ZkR2S6ptVKQqa4V09LXkv7SKQ96rn_X_w/9gCFLukZu6s.jpg" width="700">



### Example

Let's test some class named `SpringDemoApplication`.

First of all, you need to extend `SpringTest` class and pass this class to the constructor along with the port number on which you are going to run and test this Spring application.

```java
import org.hyperskill.hstest.v6.mocks.web.response.HttpResponse;
import org.hyperskill.hstest.v6.stage.SpringTest;
import org.hyperskill.hstest.v6.testcase.CheckResult;
import org.hyperskill.hstest.v6.testcase.TestCase;
import springdemo.SpringDemoApplication;

import java.util.List;

public class DemoTest extends SpringTest {
    public DemoTest() {
        super(SpringDemoApplication.class, 8889);
    }
}
```

Second, you need to add a special file with properties to allow shutting down the server externally. It could be done by specifying a resource folder in the **user's** `build.gradle` (not in `build.gradle` used for testing - user's `build.gradle` is part of the user's solution for the stage).

```groovy
plugins {
	id 'org.springframework.boot' version '2.1.5.RELEASE'
	id 'java'
}

apply plugin: 'io.spring.dependency-management'

sourceCompatibility = '11'

repositories {
	mavenCentral()
}

sourceSets.main.resources.srcDirs = ["src/resources"]

dependencies {
	implementation 'org.springframework.boot:spring-boot-starter'
	implementation 'org.springframework.boot:spring-boot-starter-actuator'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	compile("org.springframework.boot:spring-boot-starter-web")
}
```

And by specifying properties file itself.

```
server.port=8889
management.endpoints.web.exposure.include=*
management.endpoint.shutdown.enabled=true
```

Let's imagine that on URL `/api/user/` the Spring application should return a list of all users in the JSON format (in this case, there should be 2 users in the output). The test will look like this:

```java
new TestCase<>().setCheckFunc((r, a) -> {
    HttpResponse response = get("/api/user/").send();

    if (response.getStatusCode() != 200) {
        return CheckResult.FALSE("GET /api/user/ should respond with " +
            "status code 200, responded: " + response.getStatusCode() + "\n\n" +
            "Response body:\n" + response.getContent());
    }

    JsonElement json;
    try {
        json = response.getJson();
    } catch (Exception ex) {
        return CheckResult.FALSE("GET /api/user/ should return a valid JSON");
    }

    if (!json.isJsonArray()) {
        return CheckResult.FALSE("GET /api/user/ should return an array of objects");
    }

    JsonArray array = json.getAsJsonArray();

    if (array.size() != 2) {
        return CheckResult.FALSE("GET /api/user/ should initially return 2 objects");
    }

    return CheckResult.TRUE;
}),
```

Notice the method `get` - you can use it to send GET request to the tested application. You also can use `post`, `put` and `delete` methods - they all declared in the `SpringTest` class.

You can see an example with the `post` method below (for example, an application should create a new user using `POST /api/user/` and return a total number of users):

```java
private String newUser = "{\n" +
    "    \"id\": 8,\n" +
    "    \"name\": \"NEW-USER\",\n" +
    "    \"email\": \"superuser@hyperskill.org\",\n" +
    "    \"skills\": [\n" +
    "        {\n" +
    "            \"name\": \"JAVA\"\n" +
    "        },\n" +
    "        {\n" +
    "            \"name\": \"KOTLIN\"\n" +
    "        }\n" +
    "    ]\n" +
    "}";

...

new TestCase<>().setCheckFunc((r, a) -> {
    HttpResponse response = post("/api/user/", newUser).send();

    if (response.getStatusCode() != 200) {
        return CheckResult.FALSE("POST /api/user/ should respond with " +
            "status code 200, responded: " + response.getStatusCode() + "\n\n" +
            "Response body:\n" + response.getContent());
    }

    int totalUsers;
    try {
        totalUsers = Integer.parseInt(response.getContent());
    } catch (NumberFormatException ex) {
        return CheckResult.FALSE("POST /api/user/ " +
            "should create a user and return a number of users. No number was in the response.");
    }

    if (totalUsers != 3) {
        return CheckResult.FALSE("POST /api/user/ " +
            "should create a user and return a number of users. " +
            "Expected to receive \"3\", received: \"" + totalUsers + "\"");
    }

    return CheckResult.TRUE;
}),
```

