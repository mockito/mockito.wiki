# Mockito 2.1.0 _(unreleased yet)_

Mockito has not been at rest for past years, thanks to the Java community that helped to craft this version! This wiki page describes noteworthy improvements, calls out incompatible (but necessary!) changes, zooms into noteworthy implementation details, and announces new team members. Complete release notes are automatically generated and can be found [here](https://github.com/mockito/mockito/blob/master/doc/release-notes/v2.md).

We hope you will enjoy Mockito 2!

## Improvements

* Changed the mock maker engine from CGLIB to [ByteBuddy](http://bytebuddy.net). This allows Mockito to fix some long standing bugs we had with CGLIB, and pick up byte-code related improvements much quicker. ByteBuddy is a great library and Mockito team is excited to use it now as the default mock-creation engine!
* Mockito does not depend on Hamcrest anymore, this way mockito can't block any user upgrade of Hamcrest.

  There's still `MockitoHamcrest` if you need to integrate with Hamcrest

* Preliminary **Java 8** support. While Mockito is compiled against Java 6, it can detect Java 8 runtime and allows
  * to mock an interface with a default method

    ```java
    interface DM {
        int contract();
        default int default_contract() { return contract() + 1; }
    }
    ```

    ```java
    DM dm = mock(DM.class);
    given(dm.contract()).willReturn(2);

    // necessary otherwise default method is stubbed
    given(dm.default_contract()).willCallRealMethod();

    assertThat(dm.default_contract()).isEqualTo(3);
    ```

  * to return default values for `Optional` and `Stream`, respectively `java.util.Optional.empty()` and `java.util.stream.Stream.empty()`.

* Mockito JUnit runner and rule can now detect unused stubs. It is possible to revert this behaviour.
  
  ```java
  // detect unused stubs
  @RunWith(MockitoJUnitRunner.class)

  // don't detect, old behaviour
  @RunWith(MockitoJUnitRunner.Silent.class)
  ```

  or with the rule

  ```java
  // detect unused stubs
  @Rule public MockitoRule mrule = MockitoJUnit.rule();

  // don't warn user about misusage, old behaviour
  @Rule public MockitoRule mrule = MockitoJUnit.rule()
                                               .silent();
  ```

* Lazy verification is possible with new incubating `VerificationCollector` Rule:

  ```java
  @Rule
  public VerificationCollector collector = MockitoJUnit.collector();
  ```
  In a test method, all verifications are collected and reported at the end (if there are any failures):

  ```java
  IMethods methods = mock(IMethods.class);
  // Both methods are not called, but will be reported at once
  verify(methods).simpleMethod();
  verify(methods).byteReturningMethod();
  ```
  The default non-lazy way would stop at the verification of `simpleMethod` and not report the missing verification of `byteReturningMethod`.

* Improved generics signatures in several places. That should come handy for matchers especially. These methods are more Java 8 friendly. However note that some matchers that helped with generics for Java prior version 8 are now deprecated and will be removed in Mockito 3.
* Better support of generic types in deep stubs

  > **Reminder :** deeps stubs may signal that a developer is breaking the Law of Demeter

* Mockito can spy abstract classes (with no argument constructor)
* Various improvements from mock injection, to variable printing, code cleanup
* More answers : 

  * Introducing `Answers.RETURNS_SELF`, which should be useful to mock builders
  * Java 8 friendly answers `AdditionalAnswers.answer(arg1 -> arg1.toString())`

  Explore `Mockito` and especially `AdditionalAnswers` to find out the change.

* Improved `BDDMockito` API. Better mirror the Mockito stubbing API (when/then) and augment the BDD API as well :
  
  ```java
  BDDMockito.then(mock).should(inOrder).doSomething();
  BDDMockito.then(mock).shouldHaveZeroInteractions();
  BDDMockito.then(person).shouldHaveNoMoreInteractions();
  ```

* Added the possibility to access the mock creation settings via 
  
  ```java
  Mockito.mockingDetails(mock).getMockCreationSettings()
  ```

* A bit more friendliness with **JUnit 5** via 3rd party extension. The JUnit team developed a JUnit 5 extension, that allows to inject mocks in the test via method parameters : 

  ```java
  @ExtendWith(MockitoExtension.class)
  class MockitoExtensionInBaseClassTest {

    @Mock private NumberGenerator numberGenerator;
    @BeforeEach void set_stubs(@Mock MyType myType, TestInfo testInfo) {
        // do some stubs
    }

    @Test
    void firstTestWithInjectedMock(@Mock MyType myType) {
        // play with mock
    }
  }
  ```

  The extension repository is [here](https://github.com/junit-team/junit5-samples/tree/master/junit5-mockito-extension) and is **not managed by the mockito team**. Once JUnit 5 goes live we will look into providing built-in integration (in Mockito).

* Mockito Continuous Integration and Deployment improvements

For more, take a look at the list of [closed issues](https://github.com/mockito/mockito/issues?q=milestone%3A2.1+is%3Aclosed) on GH.


## Breaking changes with 1.x

* Mockito 2 now requires Java 6 as a minimum.
* Mockito does not produce the `mockito-all` artifact anymore ; this one was primarily aimed at ant users, and contained other dependencies. We felt it was time to move on and remove such artifacts as they cause problems in dependency management system like maven or gradle.
* The `Mockito` class does not inherit from `Matchers` class anymore. Instead `Mockito` and  `Matchers` classes both inherits from `ArgumentMatchers`. Also `Matchers` is now deprecated.
* `Matchers.argThat` method family had a direct dependency on hamcrest, in order to allow matchers to work without Hamcrest we had to move these API to `MockitoHamcrest`. The change is simply

  change 

  ```java
  Matchers.argThat()
  Matchers.charThat()
  // similar hamcrest method
  ```

  to 

  ```java
  MockitoHamcrest.argThat()
  MockitoHamcrest.charThat()
  // similar hamcrest method
  ```

* anyX() and any(SomeType.class) matchers now reject nulls and check type. This has been long waited feature, making Mockito syntax more intuitive. _(In the following list `T` represents some type like `Integer`, `List`)_

  * `<T> T any()` will matches anything including `null`
  * `T anyT()` / `<T> any(Class<T>)` are aliases of `<T> isA(T)`, will matches **non-null** object of given type. e.g. : 
    * `int anyInt()` won't match `null` (for `Integer`s) anymore
    * `int anyString()` won't match `null` (for `String`s) anymore, and will check the object is indeed a `String`
    * `int anyMap()` won't match `null` (for `Map`s) anymore, and will check the object is indeed a `Map`
    * `<T> List<T> anyListOf(Class<T>)` will match **non-null** `List`, and will check the object is indeed a `List`

  Collection type matching are shallow, it means matchers won't verify the type of contained elements, instead it relies on the compiler to warn users on generic misuses.

* Some public APIs have been tweaked with varargs, this shouldn't affect a lot of user. However for library developers that rely on binary compatibility, it may require slight work.

  ```java
  BDDMockito.given(mock.invocation()).willThrow(Throwable) // mockito 1.x
  BDDMockito.given(mock.invocation()).willThrow(Throwable...) // mockito 2.x
  ```

* `MockMaker` now declares a new method `isTypeMockable(Class<?>)` which must be implemented. Framework integrators were requesting this feature.
* Deprecated symbols in 1.x have been removed, like

  * `MockitoAnnotations.Mock`
  * Other internal classes that were previously public like : `org.mockito.internal.stubbing.defaultanswers.Answers`

* Various internal changes that may impact library developers

  * Package change
  * Some classes are now static

For more, take a look at the list of [incompatible changes](https://github.com/mockito/mockito/issues?utf8=%E2%9C%93&q=label%3A%221.*%20incompatible%22%20) on GH.

## Under the hood

Mockito switched from CGLIB to the great library ByteBuddy to make mocks. This change allows Mockito to make better mocks (like copying the annotations of the mocked type). Globally switching to ByteBuddy fixed a number of issues we couldn't fix with CGLIB and globally improved mocks behaviour.

If you don't know the project go to [the project's repository](https://github.com/raphw/byte-buddy). It has been coded by Rafael Winterhalter, one of the core Mockito developers. He does spent a lot of time making byte-code manipulations easier. Thanks Rafael.


## Project activities

Tim Van Der Lippe set up a waffle, which is a board that connects to the GitHub issues / pull requests APIs and as such allows to track and organize activities on the project.

The page is available here : https://waffle.io/mockito/mockito

## Team changes

The team has changed quite a bit and four developers have joined the project :

* Rafael Winterhalter
* Tim Van Der Lippe
* Marcin Grzejszczak
* Marcin Zajączkowski

## Special thanks

Some contributors outside the team greatly helped the project and deserve a special mention, Thanks guys

* Christian Schwarz for PR, reviews and code
* Pascal Schumacher for PR, reviews and code
* Éric Lefevre-Ardant for his long running and continuous support on the mailing-list