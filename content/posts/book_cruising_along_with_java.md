---
title: "Cruising Along With Java"
date: 2026-08-28T22:15:15-06:00
draft: false
---

# Chapter 1 - The Evolution of Java

## Recent Changes to Java

- 8 Functional programming capabilities
- 9 Modularization
- 10 Local variable inference
- 11 Local variable syntax for lambda parameters
- 14 switch expression
- 15 Text blocks
- 16 Pattern matching for instance Records
- 17 Sealed classes
- 21 Pattern matching for switch Record patterns
- 22 Unnamed Variables and Patterns
- 24 Stream Gatherers

# Chapter 2 - Using Type Inference

## Generics and Type Witness

### typeinference/vsca/GenericsTypeInference.java

```java
List<String> justOne = Collections.singletonList("howsy");
List<String> nothingHere = Collections.emptyList();
```

### typeinference/vsca/GenericsTypeInference.java

```java
List<Integer> nothingHereToo = Collections.<Integer>emptyList();
//Redundant Type Witness
```

### typeinference/vsca/GenericsTypeWitness.java

```java
public class GenericsTypeWitness {
  public <T> void process(Consumer <T> consumer) {}
  public static void display(int value) {}

  public static void main(String[] args){
    GenericsTypeWitness instance = new GenericsTypeWitness();

      instance.process(input -> display(input)); //ERROR
                                                 //error: incompatible types: Object cannot be converted to int
  }
}
```

### typeinference/vsca/GenericsTypeWitness.java

```java
instance.<Integer>process(input -> display(input));
```

## Diamong Operatior Enhencements

### typeinference/vsca/Diamond.java

```java
Map<String, List<Integer>> scores = new HashMap<String, List<Integer>>();
```

### typeinference/vsca/Diamond.java

```java
Map<String, List<Integer>> scores = new HashMap<>();
```

### typeinference/vsca/Diamond.java

```java
Map<String, List<Integer>> scores = new HashMap<>() {

};
```

## Lambda Expressions Paramters Type Inference

### typeinference/vsca/Lambda.java

```java
number.forEach((Integer number) -> System.out.println(number * 2));
```

### typeinference/vsca/Lambda.java

```java
number.forEach((number) -> System.out.println(number * 2));
```

### typeinference/vsca/Lambda.java

```java
number.forEach(number -> System.out.println(number * 2));
```

### typeinference/vsca/Lambda.java

```java
number.forEach((@NotNull number) -> System.out.println(number * 2)); //ERROR
```

### typeinference/vsca/Lambda.java

```java
number.forEach((@NotNull var number) -> System.out.println(number * 2));
```

### typeinference/vsca/LambdaTypeInferenceFall.java

```java
List<String> languages =
List.of("Java", "Kotlin", "Scala", "Groovy", "Clojure", "JRuby");

languages.stream()
  .sorted(comparing(name -> name.length()))
  .forEach(System:out:println);
```

### typeinference/vsca/LambdaTypeInferenceFall.java

```java
.sorted(comparing(name -> name.length()).reversed())
//ERROR:    cannot find simbol length() on variable name of type Object
```

### typeinference/vsca/LambdaTypeInferenceFall.java

```java
.sorted(comparing((String name) -> name.length()).reversed())
```

### typeinference/vsca/LambdaTypeInferenceFall.java

```java
.sorted(comparing(String::length).reversed())
```

## Local Variable Type Inference

### typeinference/vsca/LocalVariable.java

```java
public static void greet() {
  String message = "Hello there";

  System.out.println(message);
}
```

### typeinference/vsca/LocalVariable.java

```java
var message = "Hello there";
```

### typeinference/vsca/OtherLocalVariable.java

```java
HashMap<String, List<Integer>> scores = new HasMap<String, List<Integer>();
```

### typeinference/vsca/OtherLocalVariable.java

```java
var scores = new HasMap<String, List<Integer>();
```

### Number of Cores

```java
var numberOfCores = Runtime.getRuntime().availableProcessors();
```

### Group of Languages

```java
List<String> languages =
  List.of("C++", "C", "Erlang", "Elm", "Haskell", "Ruby", "Python");

List<String> languages =
  List.of("Java", "Kotlin", "Scala", "Groovy", "Clojure", "JRuby");

Map<Integer, List<String> namesByLength = languages.stream()
  .collect(groupingBy((String name) -> name.length(),
  mapping((String name) -> name.toUpperCase(), toList())));

Map<Integer, List<String>> jvmNamesByLength = jvmNamesByLength.stream()
  .collect(groupingBy((String name) -> name.length(),
  mapping((String name) -> name.toUpperCase(), toList())));
```

### Group of Languages

```java
Collector<String, ?, Map<Integer, List<String>>> groupingCriteria =
  groupingBy((String name) -> name.length(),
  mapping((String name) -> name.toUpperCase(), toList()));

Map<Integer, List<String> namesByLength = languages.stream()
  .collect(groupingCriteria);

Map<Integer, List<String>> jvmNamesByLength = jvmNamesByLength.stream()
  .collect(groupingCriteria);
```

### Group of Languages

```java
var groupingCriteria =
  groupingBy((String name) -> name.length(),
  mapping((String name) -> name.toUpperCase(), toList()));

var namesByLength = languages.stream()
  .collect(groupingCriteria);

var jvmNamesByLength = jvmNamesByLength.stream()
  .collect(groupingCriteria);
```

## var:Not a Type nor a Keyword

## typeinference/vsca/TypeInferred.java

```Java
public class TypeInferred {
  public static void main(String[] args) {
    var message = "hello  there";
    var max = 1000;
    var instance = new TypeInferred();
  }
}
```

## typeinference/vsca/NotKeyWord.java

```java
var PI = Math.PI;
String var = "please don't"; //Possible, but not a good idea
//var var = "please don't"; //Also possible, buy avoid

System.out.println(var); //prints: please don't
```

# Chapter 3 - Reducing Clutter with Text Blocks

## From Noisy to Nice

### textblocks/vsca/CreateMessage.java

```java
public static String createMessage() {

  String message = "Thank you for your purchase.";
  message += " We hope you had a pleasant experience.\n\n";
  message += "We request that you take a few minutes ";
  message += "to provide your feedback.\n\n";
  message += "Please fill out the survey at https://survey.example.com\n\n";
  message += "If you have any questions or comments, ";
  message += "please click on the \"Support\" link\n";
  message += "at https://www.example.com.\n";

  return message;
}
```

### textblocks/vsca/CreateMessageConcise.java

```java
public static String createMessage() {
  var message = """
    Thank you for your purchase. We hope you had a pleasant experience.

    We request that you take a few minutes to provide your feedback.

    Please fill out the survey at https://survey.example.com

    If you have any questions or comments, please click on the "Support" link
    at https://www.example.com.
    """;

  return message;
}
```

### textblocks/shoutput/runCreateMessageConcise.sh.ouput

```terminal
  public static java.lang.String createMessage();
    Code:
      0: ldc #7 // String Thank
you for your purchase. We hope you had a pleasant
experience.\n\nWe request that you take a few minutes to
provide your feedback.\n\nPlease fill out the survey
at https://survey.example.com\n\nIf you have any
questions or comments, please click on the \"Support\"
link\nat https://www.example.com.\n
```

## Embedding Strings

### textblocks/vsca/Escapes.java

```java
String message = "The \'National Weather Service\' has issued a " +
  "\"severe\" thunderstorm warning\nfor tomorrow. " +
  "Please \"\"\"stock up\"\"\" on the essentials you'll need " +
  "during\nthe adverse weather.\n\n\\Approved for general distribution\\";
```

## Smart Identations

### textblock/vsca/PreserveIndentation.java

```java
public class PreserveIndentation {
  public static String preserveIndentation() {
    var message = """
      If you like
          you can ask the indentations
      to be preserved, unaltered, like in this example.
    """;

    return message;
  }

  public static void main(String[] args){
    System.out.println("----------");
    System.out.print(preserveIndentation());
    System.out.println("----------");
  }
}
```

### textblocks/vsca/IndentationError.java

```java
var message =
  The compiler can keep an eye
          on lines like this with
  indentation errors""";
```

## Trailling Spaces and Special Escapes

### textblocks/vsca/SpecialEscapes.java

```java
public class SpecialEscapes {
  public static String specialEscapes() {
    var message = """
    This line has 3 spaces in the end
    This one has too, but is preserved \s
    This line is appended\
    with the next
      This is intentionally indented. """;

    return message;
  }

  public static void main(String[] args) {
    System.out.println(specialEscapes().replaceAll(" ", "~"));
  }

}
```

## Creating XML Documents Using Text Blocks

### textblocks/vsca/XML.java

```java
Map<String, String> authors = Map.of("Java", "Gosling", "Ruby", "Matsumoto", "JavaScript", "Eich");

Map<String, Integer> years = Map.of("Java", 1995, "Ruby", 1996, "JavaScript", 1995);
```

### Target

```xml
<languages>
  <language name="Java">
    <author>Gosling</author>
    <year>1995</year>
  </language>
  <language name="JavaScript">
    <author>Eich</author>
    <year>1995</year>
  </language>
  <language name="Ruby">
    <author>Matsumoto</author>
    <year>1996</year>
  </language>
</languages>
```

### textblocks/vsca/XML.java

```java
String document = "<languages>\n";

for(String name : new TreeSet<String>(authors.keySet())) {
  document += " <language name=\"" + name + "\">\n" +
    " <author>" + authors.get(name) + "</author>\n" +
    " <year>" + years.get(name) + "</year>\n";
  document += " </language>\n";
}

document += "</languages>";
```

### textblocks/vsca/XMLConcise.java

```java
var language = """
  <language name="%s">
    <author>%s</author>
    <year>%d</year>
  </language>
  """.indent(2);

var childElements = authors.keySet()
  .stream()
  .sorted()
  .map(name -> language.formatted(name, authors.get(name), years.get(name)))
  .collect(joining(""));

return """
  <languages>
  %s\
  </languages>""".formatted(childElements);
```

## Creating JSON Output Using Text Blocks

### Target

```json
{
  "languages": [
    {
      "language": {
        "name": "Java",
        "author": "Gosling",
        "year": 1995
      }
    },
    {
      "language": {
        "name": "JavaScript",
        "author": "Eich",
        "year": 1995
      }
    },
    {
      "language": {
        "name": "Ruby",
        "author": "Matsumoto",
        "year": 1996
      }
    }
  ]
}
```

### textblocks/vsca/JSON.java

```java
var document = "{\n" +
  " \"languages\": [\n";

boolean first = true;

for(var name : new TreeSet<String>(authors.keySet())) {
  if(!first) {
    document += ",\n";
  }

  first = false;

  document += " {\n \"language\": {\n" +
    " \"name\": \"" + name + "\",\n" +
    " \"author\": \"" + authors.get(name) + "\",\n" +
    " \"year\": " + years.get(name) + "\n" +
    " }\n }";
}

document += "\n ]\n}";
```

### textblocks/vsca/JSONConcise.java

```java
var language =  """
  {
    "language": {
      "name": "%s",
      "author": "%s",
      "year": "%d"
    }

  }""".indent(4);

var childElements = authors.keySet()
  .stream()
  .sorted()
  .map(name -> language.formatted(name, authors.get(name), years.get(name)))
  .map(String::stripTrailing)
  .collect(joining("," + System.lineSeparator()));

return """
  {
    "languages": [
      %s
    ]
  }""".formatted(childElements);
```

# Chapter 4 - Programming with Records

## From Verbose to Succinct

### The old way

```java
public class Location {
  private final double latitude;
  private final longitude;

  public Location(double latitude, double longitude){
    this.latitude = latitude;
    this.longitude = longitude;
  }

  public double getLatitude() { return latitude; }
  public double getLongitude() { return longitude; }
}
```

### records/vsca/Location.java

```java
public record Location(double latitude, double longitude) {}
```

## Components, Fields, Getters, and Metadata.

```java
var lat = alcatraz.latitude();
var lon = alcatraz.longitude();

System.out.println(lat);
System.out.println(lon);

locations.stream()
  .map(Location::latitude)
  .forEach(System.oit::println);

System.out.println("hello a record: " + "hello".getClass().isRecord());
System.out.println("alcatraz a record: " + alcatraz.getClass().isRecord());

for(RecordComponent component : alcatraz.getClass().getRecordComponents()) {
  var name = component.getName();
  var type = component.getType();

  Object value = component.getAccessor().incoke(alcatraz);

  System.out.println(type + " " + name + "has value " +vale);
}
```

## Extend of Immutability

```java
var alcatraz = new Location(37.827, -122.423);
alcatraz.lcatitude = 0,0;
```

This code will be met with a sterm error message from the compiler

```terminal
vsca/Location.java:8:
  error: cannot assign a value to final variable latitude
    alcatraz.latitude = 0.0;

1 error
```

Let's take a closer look at this so we can avoid the mistake of assuming records guarantee immutability. Suppose we have a Server record that holds details about a server in a enterprise.

```java
public record Server(String id, StringBuilder name) { //Bad idea
  public static void main(String[] args) {
    var server1 = new Server("S1", new StringBuilder("app1"));

    System.out.println(server1);

    //Can't assign to server1.id
    //Can't assign to server1.name

    server1.name().append("-- production");

    System.out.println(server1);
  }
}
```

## Built-in Methods

When you define a redord in its most rudimentary form, you automatically get:

- a constructor to initialize the fields for each of the components
- getters for each of the components
- a toString() method to display the values of each component
- an equals() method for value based comparison
- a hashCode() method that creates an appropriate hash code value for the redord instance based on the values in the components

```java
var location1 = new Location(40.6892, -74.0445);
var location2 = new Location(40.6892, -74.0445);
var location3 = new Location(27.9881, 86.9250);

System.out.println(location1.latitude());
System.out.println(location1); //using toString()

System.out.println(location1.hashCode());
System.out.println(location2.hashCode());
System.out.println(location3.hashCode());

System.out.println(location1.equal(location2));
System.out.println(location1.equal(location3));
```

## Implementing interfaces

Records, being classes, are permitted to implement interfaces. What interfaces a record may implement is of course domain- and application-dependent. It may be hard to imagine why a record would implement interfaces like Runnable o Callable<T>. But it's conceivable that a record could implemnt interfaces that may provide consistency in data handling.

```java
public interface Json {
  String generateJson();
}
```

We can easily evolve the Location record to implement the json interface

```java
public record Location(double latitude, double longitude) implements Json {
  @Override
  public String generateJson() {
    return """
    {
      "latitude": %g,
      "longitude": %g
    }
    """.formatted(latitude, longitude);
  }
}
```

## Restrictions for the Greater Good

- Records aren't allowed from any classes or other records
- Records can't serve as a base class

## Considering a Custom Canonical Constructor?

Java allows you to create a canonical constructor for Recordsm but also provides a newer compact constructor.

```java
public record Location(double latitude, double longitud) {
  public Location(double latitude, double longitude) { //not preferrable
    if(latitude < -90 || latitude > 90 || longitude < -180 || longitude > 180 ){
        throw new RuntimeException("The location is out of this world");
    }

    this.latitude = Math.round(latitude * 100.0) / 100.0;
    this.longitude = longitude;
  }
}
```

## Preferring the Compact Constructor

Think of the constructor more like a preprocessor than a constructor.
Use the compact constructor to validate, transform, and/or cleanse datam and leave the initialization of the fields to the autogenerated canonical constructor.

```java
public record Location(double latitude, double longitude) {
  public Location {
    if(latitude < -90 || latitude > 90 || longitude < -180 || longitude > 180 ){
      throw new RuntimeException("The location is out of this world");
    }
  latitude = Math.round(latitude * 100.0) / 100.0;
  }
}
```

This makes the code more extensible and honors the Open-Closed Principle.
Let's recap what we've done. You may write a compact constructor or a custom canonical constructor, but not both. If you only want to initialize fields and have no need to validate of transform datam then don't write either the compact constructor or the canonical constructor. The default constructor provided is adequate in this case. But if you need to write one, then write the compact constructor instead of the custom canonical constructor, as that's simplre, less verbose, less error-prone, and simply looks cool compared to the all-too-familiar constructor.

## Creating a Custom Noncanonical Constructor

```java
public record Location(double latitude, double longitude) {
  public Location {
    if(latitude < -90 || latitude > 90 || longitude < -180 || longitude > 180 ){
      throw new RuntimeException("The location is out of this world");
    }
  latitude = Math.round(latitude * 100.0) / 100.0;
  }

  public Location(String position) {
    this(Double.parseDouble(position.split(":")[0]),
    Double.parseDouble(position.split(":")[1]));
  }
}
```

## (local) Records as Tuples.

A tuple is an immutable data structure of a finite ordered squence of elements.

```java
public Stocks {

  public static void main(String[] ticker) {
    return 200 + ticker.chars().sum();
  }

  public static void main(String[] args) {
    var tickers = List.of("GOOG", "MSFT", "AMZN", "ORCL", "INTC");

    printlPricesOver500(tickers);
  }
}
```

```java
public static printlPricesOver500(List<String> tickers) {
  tickers.stream()
    .map(ticker -> simulatePrice(ticker))
    .filter(price -> price > 500)
    .forEach(System.out::println);
```

The overridden toString() method will be invoked automatically when forEach calls the println() method to print the instances.

```java
public static void printPricesOver500(List<String> tickers) {
  record Stock(String ticker, int price) {
    @Override
    public String toString() {
      return String.format("Ticker: %s Price: $%d", ticker, price);
    }
  }

  ticker.stream()
    .map(ticker -> new Stock(ticker, simulatePrice(ticker)))
    .filter(stock -> stock.price() > 500)
    .forEach(System.out::println);
}
```

# Chapter 5 - Designing with Sealed Classes and Interfaces

To facilitate such requirements Java has evolved to include sealed classes and sealed interfaces. An interface or a class marked as sealed clearly specifies what can be implemented or extended from it. This provided a way to close the hierarchy with only the desired memebers. Any attempt to extend the hierarchy further will result in a compilation error.

## Need for a Closed Hierarchy

Like seaed classes, enums also provide the capability to create a closed hierarchy. "Should we choose an enum or sealed classes?" is a reasonable question.

Prefer enum if you're designing a closed set og fixed predetermined constants, like the JDK's DayOfWeek enum. The values that are part of an enum share the same properties and methods.

To close the hierarchy of classes that aren't part of a fixed set of constants use sealed. Unlike enums, sealed classes that are part of a closed hierarchy may have different methods and properties. You also have the flexibility to extend the hierarchy to multitple levels.

## Using sealed

### sealed/ex1/dot/lights/TrafficLight.java

```java
package dot.lights;

public sealed abstract class TrafficLight {
  public void turnRed() {}
  public void turnYellow() {}
  public void turnGreen() {}
  //...
}

final class VerticalTrafficLight extends TrafficLight {}
final class HorizontalTrafficLight extends TrafficLight {}
```

### sealed/ex1/dot/lights/TrafficLightFactory.java

```java
package dot.lights;

public class TrafficLightFactory {
  public static TrafficLight createVertical() {
    return new VerticalTrafficLight();
  }

  public static TraffictLight createHorizontal() {
    return new HorizontalTrafficLight();
  }
}
```

## Sealed realted metadata

### sealed/ex1/dot/use/Examine.java

```java
package dot.use

import dot.light.TraffictLight;
import dot.light.TraffictLightFactory;

public class Examine {
  public static void printInfo(Class<? extends TraffictLight> klass) {
    System.out.println(klass.getSimpleName());
    System.out.println("Sealed?: " + klass.isSealed());

    System.out.println("Permitted subclasses:");
    var permittedSubClass = klass.getPermittedSubclasses();

    if(permittedSubClass != null) {
      for(var permitted : klass.getPermittedSubclasses()) {
        System.out.println(permitted);
      }
    }
  }

  public static void main(String[] args) {
    printInfo(TraffictLightFactory.createVertical().getClass());
    System.out.println("--------");
    printInfo(TraffictLightFactory.createHorizontal().getClass());
    System.out.println(TrafficLight.class);
  }
}
```

## Using the permits Clause

### sealed/ex1/dot/RailroadLight.java

```java
package dot.ligths;

final class RailroadLight extends TrafficLight {}
```

```java
package dot.lights;

public sealed abstract class TraffictLight
  permits VerticalTrafficLight, HorizontalTrafficLight, RailroadLight {
  public void turnRed() {}
  public void turnYellow() {}
  public void turnGreen() {}
  //...
}
```

## Constraints on the subclasses

### Packages of Subclasses

```java
package dot.lights.railway;

import dot.lights.TrafficLight;

public final class RailroadLight extends TrafficLight {}
//this change will derail without modules
```

```java
package dot.lights

import dot.lights.railway.RailroadLight; // only line that was change

public sealed abstra class TraffictLight
  permits VerticalTrafficLight, HorizontalTrafficLight, RailroadLight {
  public void turnRed() {}
  public void turnYellow/() {}
  public void turnGreen() {}
  //...
}

final class VerticalTrafficLight extends TraffictLight {}
final class HorizontalTrafficLight extends TraffictLight {}
```

```terminal
dot/lights/TraffictLight.java:6: error: class TraffictLight in unnamed module cannot extend a sealed class in a different package permits VerticalTrafficLight, HorizontalTrafficLight, RailroadLight {

1 error
```

When not using Java modules, a sealed class or interface and all its permitted subclasses are required to be in the same package, though they may be palced in different files.

### Declaration of subclasses

```java
package dot.power

public sealed interface PoderSource {

  public sealed interface PowerSource {
    void drawEnergy();
  }
}
```

### seald/ex1/dot/power/PowerSource.java

```java
final class ElectricGrindSource implement PowerSource {
  public void drawEnergy() {}
}
```

### sealed/ex1/dot/power/PowerSource.java

```java
sealed interface GreenPower extends PowerSource
  permits SolarPower, WindPower {}

final class SolarPower implement GreenPower {
  public void drawEnergy() {}
}

final class WindPower implements GreenPower {
  public void drawEnergy() {}
}
```

### sealed/ex1/dot/power/PowerSource.java

```java
non-sealed interface ExperimentalPower extends PowerSource {}
```

### sealed/ex1/dot/power/LaughterPower.java

```java
package dot.power;

class LaughterPower implements ExperimentalPower {
  public void drawEnergy() {}
}
```

# Chapter 6 - Switching to Switch Expression

## From Statements to Expressions

### switch/vsca/Grade.java

```java
public class Grade {
  public static void main (String [] args) {
    List.of(59, 64, 76, 82, 94, 100)
      .stream()
      .map(Grade::gradeFor)
      .forEach(System.out::println)
  }
}
```

### switch/vsca/Grade.java

```java
public static String gradeFor(int score) {
  String letterGrade = "";

  if(score >= 90) {
    letterGrade = "A";
  } else if(score >= 80) {
    letterGrade = "B";
  } else if(score >= 70) {
    letterGrade = "C";
  } else if(score >= 60) {
    letterGrade = "D";
  } else {
    letterGrade = "F";
  }

  return "Grade for score %d is %s". formatted(score, letterGrade);
}
```

```java
public class String gradeFor(int score) {
  String letterGrade = "";

  switch(Math.min(score / 10 , 10 )) {
    case 10:
      letterGrade = "A";
      break;
    case 9:
      letterGrade = "A";
      break;
    case 8:
      letterGrade = "B";
      break;
    case 7:
      letterGrade = "C";
      break;
    case 6:
      letterGrade = "D";
      break;
    default:
      letterGrade = "F";
      break;
  }
return "Grade for score %d is %s".formatted(socore, letterGrade);
}
```

```java
public static String gradeFor(int score) {
  final String letterGrade = switch(Math.min(score / 10, 10)){
    case 10 -> "A";
    case 9 -> "A";
    case 8 -> "B";
    case 7 -> "C";
    case 6 -> "D";
    default -> "F";
  };
return "Grade for score %d is %s".formatted(score, letterGrade);
}
```

## Using Multiple Labels in a Case

### switch/vsca/DiceScores.java

```java
public class DiceScores {
  public static void main(String[] args) {
    var rolls = List.of(3, 5, 3, 4, 6, 1);

    var totalScore = rolls
      .stream()
      .mapToInt(DiceScores::scoreForAPip)
      .sum();

    var result = "Total score after rolling dice %d time is %d"
      .formatted(roll.size(), totalScore);

    System.out.println(result);
  }
}
```

### switch/vsca/DiceScores.java

```java
public static int scoreForAPip(int pip) {
  return switch(pip) {
    case 1 -> 100;
    case 2 -> 2;
    case 3 -> 3;
    case 4 -> 3;
    case 5 -> 5;
    case 6 -> 50;
    default -> 0;
  };
}
```

### switch/vsca/DiceScoresMultiMatch.java

```java
return switch(pip) {
  case 1 -> 100;
  case 2 -> 2;
  case 3, 4 -> 3;
  case 5 -> 5;
  case 6 -> 50;
  default -> 0;
};
```

## Cases with Non-expressions

```java
case label1, label2, label3, ... -> expression;
```

of

```java
case label1, label2, label3, ... -> throw new RuntimeException(...);
```

```java
case label1, label2, label3, ... ->
  ...multiple lines of code...
  ...multiple lines of code...
```

```java
return switch(pip) {
  case 1 -> {
    logger.log(level.WARNING, "high score observed");
    yield 100;
  }
  case 2 -> 2;
  case 3, 4 -> 3;
  case 5 -> 5;
  case 6 -> 50;
  default -> {
    logger.log(Level.SEVERE, "invalid roll of dice: " + pip);
    yield 0;
  }
};
```

## Completeness of a switch Expression

```java
return switch(pip) {
  case 1 -> {
    logger.log(level.WARNING, "high score observed");
    yield 100;
  }
  case 2 -> 2;
  case 3, 4 -> 3;
  case 5 -> 5;
  case 6 -> 50;
  // ERROR
};
```

### swtich/vsca/Pip.java

```java
public enum Pip { ONE, TWO, THREE, FOUR, FIVE, SIX }
```

```java
return switch(pip) {
  case ONE -> {
    logger.log(level.WARNING, "high score observed");
    yield 100;
  }
  case TWO -> 2;
  case THREE, FOUR -> 3;
  case FIVE -> 5;
  case SIX -> 50;
};
```

# Chapter 7 - Using Powerful Patter Matching

## PAtter Matching with instanceof

### pattern/vsca/CheckBlank.java

```java
public void process(CharSequence data) {
  if(data instanceof String) {
    System.out.println("The data is blank?: " + data.isBlank()); //ERROR
  }
}
```

```java
if(data instanceof String) {
  String str = (String) data;
  System.out.println("The data is blank?: " + data.isBlank()); // NO ERROR :)
}
```

```java
if(data instanceof String str) {
  System.out.println("The data is blank?: " + data.isBlank()); // BETTER :D
}
```

```java
public String stringAndNotEmpty(CharSequence data) {
  return data instanceof String str && !str.isBlank() ? "yep" : "nope";
}
```

## Using Type Matching

### pattern/vsca/Trade.java

```java
public interface Trade {}
```

### pattern/vsca/Buy.java

```java
public record Buy(String ticker, int quantity) implements Trade {}
```

### pattern/vsca/Sell.java

```java
public record Sell(String ticker, int quantity) implements Trade {}
```

### pattern/vsca/TradingException.java

```java
public class TradingException extends RuntimeException {
  public TradingException(String message) {
    super(message);
  }
}
```

### pattern/vsca/ProcessTrade.java

```java
public class ProcessTrade {

  public static boolean performPurchase(String ticker, int quantity) {
    System.out.println("performing a purchase operation for " + ticker);
    return true;
  }

  public static boolean performSell(String ticker, int quantity) {
    System.out.println("performing a sell operation for " + ticker);
    return true;
  }
}
```

### pattern/vsca/ProcessTrade.java

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
    default -> thrown new TradingException("invalid trade");
  }
}
```

### patter/vsca/ProcessTrade.java

```java
public static void main(String[] args) {
  System.out.println(processTrade(new Buy("GOOG", 1000)));
  System.out.println(processTrade(new Sell("TSLA", 500)));
  System.out.println(processTrade(new Buy("AAPL", 1000)));
  System.out.println(processTrade(new Sell("AMZN", 2000)));
}
```

### pattern/vsca/ProcessTrade.java

```java
switch(trade) {
  case Buy buy: return performPurchase(buy.ticker(), buy.quantity());
  case Sell sell: return performSell(sell.ticker(), sell.quantity());
  default: thrown new TradingException("invalid trade");
}
```

### pattern/vsca/ProcessTrade.java

```java
switch(trade) {
  case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
  case Sell sell -> performSell(sell.ticker(), sell.quantity());
  case Trade unexpected -> thrown new TradingException("invalid trade");
}
```

## Matching null

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
    default: thrown new TradingException("invalid trade");
  }
}
```

Let's call this method with argument instead of a valid instance of Buy or Sell

```java
try {
  System.out.println(processTrade(null));
} catch(Exception ex) {
  System.out.println(ex);
}
```

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    case null -> {
      System.out.println("null is a smell");
      throw new TradingException("trade was null !!!");
    }
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
    default -> thrown new TradingException("invalid trade");
  }
}
```

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
    case null, default -> thrown new TradingException("invalid trade");
  }
}
```

## Guarded patterns

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    case Buy buy when buy.quantity() > 5000 -> {
      generateAuditEventFor(buy);
      yield performPurchase(buy.ticker(), buy.quantity());
    }
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
    case Trade unexpected -> throw new TradingException("invalid trade");
  };
}
```

```terminal
System.out.println(new Buy("GOOG", 5001));
System.out.println(new Sell("TSLA", 1000));
```

```terminal
Audit request generated for Buy[ticker=GOOG, quantity=5001]
performing a purchase operation for GOOG
true
performing a sell operation for TSLA
true
```

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    case Buy buy when buy.quantity() > 5000 -> {
      generateAuditEventFor(buy);
      yield performPurchase(buy.ticker(), buy.quantity());
    }
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell when sell.quantity() > 500 && sell.ticker().equals("TSLA") -> {
      generateAuditEventFor(sell);
      yield performSell(sell.ticker(), sell.quantity());
    }
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
    case Trade unexpected -> throw new TradingException("invalid trade");
  };
}
```

```terminal
Audit request generated for Buy[ticker=GOOG, quantity=5001]
performing a purchase operation for GOOG
true
Audit request generated for Sell[ticker=TSLA, quantity=1000]
performing a sell operation for TSLA
true
```

```java
public statci boolean precessTrade(Trade trade) {
  return switch(trade) {
    case Buy buy when buy.quantity() > 5000 -> {
      generateAuditEventFor(buy);
      yield performPurchase(buy.ticker(), buy.quantity());
    }
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell when sell.quantity() > 500 && sell.ticker().equals("TSLA") -> {
      generateAuditEventFor(sell);
      yield performSell(sell.ticker(), sell.quantity());
    }
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
    case Trade unexpected -> throw new TradingException("Invalid trade");
  }
}
```

```terminal
Audit request generated for Buy[ticker=GOOG, quantity=5001]
performing a purchase operation for GOOG
true
Audit request generated for Sell[ticker=TSLA, quantity=1000]
performing a sell operation for TSLA
true
```

## Dominance Check

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    //ERROR
    case Trade unexpected -> throw new TradingException("invalid trade");
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
  };
}
```

```terminal
error: this case label is dominated by a preceding case label
       case Sell sell -> performSell(sell.ticker(), sell.quantity());
```

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    //ERROR
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Buy buy when buy.quantity() > 5000 -> {
      generateAuditEventFor(buy);
      yield performPurchase(buy.ticker(), buy.quantity());
    }
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
    case Trade unexpected -> throw new TradingException("invelid trade");
  };
}
```

```terminal
error: this case label is dominated by a preceding case label
       case Buy buy when buy.quantity() > 5000 -> {
```

## Completeness Check

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
  };
}
```

```terminal
error: the switch expression does not cover all possible input values
       return switch(trade) {
```

## Completeness Check and Sealed Classes/Interfaces

```java
public sealed interface Trade permits Buy, Sell {}
```

```java
public static boolean processTrade(Trade trade) {
  return switch(trade) {
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
  };
}
```

```terminal
performing a purchase operation for GOOG
true
performing a sell operation for TSLA
true
performing a purchase operation for AAPL
true
performing a sell operation for AMZN
true
```

## Deciding to Use default or Not

```java
public sealed interface TimeOfDay {}
```

```java
final class Day implements TimeOfDay {}
```

```java
final class Night implements TimeOfDay {}
```

```java
public class ProcessTimeOfDay {
  public static String greet(TimeOfDay timeOfDay) {
    return switch(timeOfDay){
      case Day day -> "good day";
      case Night night -> "good night";
    };
  }
}
```

```java
public class Exercise {
  public static void main(String[] args) {
    try {
      for(var subClasses : TimeOfDay.class.getPermittedSubclasses()) {
        var instance = (TimeOfDay) subClasses.getDeclaredConstructor().newInstance();
        System.out.println(ProcessTimeOfDay.greet(instance));
      }
    } catch(Exception ex) {
      Syste.out.println(ex);
    }
  }
}
```

```java
final class Dawn Implements TimeOfDay {}
```

```terminal
good day
good night
java.lang.MatchException
```

## Pattern Matching Primitice Types

```java
int max = 1000;
double radium226HalfLifeYears = 1600.00;
double radium228HalfLifeYears = 6.70;
doble ageOfUniverse = 13_700_000_000.00;

var isTrue = max instanceof double; //unconditional (compile time)
var isAlsoTrue = radium226HalfLifeYear instanceof int; //exact (runtime)
var isFalse = radium228HalfLifeYears instanceof int; //not exact (runtime)
var isAlsoFalse = ageOfUniverse instanceof int; //not exact (runtime)
```

```java
record Tire(double pressure) {}
```

```java
public static TirePressureCheck {
  public static void main(String[] args) {
    System.out.println(checkPressure(new Tire(30.25)));
    System.out.println(checkPressure(new Tire(30.0)));
    System.out.println(checkPressure(new Tire(32.0)));
    System.out.println(checkPressure(new Tire(33.9)));
  }
}
```

```java
//method of TirePressureCheck
public static String checkPressure(Tire tire) {
  var recommendation = switch(tire.pressure()) {
    case int i when i == 32 -> "tire looks good";
    case double d when i == 32 -> "deflate tire a little";
    case double d -> "tire needs more air";
  };
  return "%.2f PSI, %s".formatted(tire.pressure(), recommendation);
}
```

```terminal
30.25 PSI, tire needs more air
30.00 PSI, tire needs more air
32.00 PSI, tire looks good
33.90 PSI, deflate tire a little
```

## Destructuring Records When Pattern Matching

```java
public static boolean processTrade {
  return switch(trade) {
    case Buy buy -> performPurchase(buy.ticker(), buy.quantity());
    case Sell sell -> performSell(sell.ticker(), sell.quantity());
  };
}
```

```java
public static boolean processTrade {
  return switch(trade) {
    case Buy(String ticker, int count) -> performPurchase(ticker, quantity);
    case Sell(String ticker, int count) -> performSell(ticker, quantity);
  };
}
```

## Type Inference with Destructuring Records

```java
public static boolean processTrade {
  return switch(trade) {
    case Buy(var ticker, var count) -> performPurchase(ticker, quantity);
    case Sell(String ticker, int count) -> performSell(ticker, quantity);
  };
}
```

## Unamed Variables in Pattern Matching

```java
case Buy(var ticker, var count) -> {
  System.out.println("Buying " + ticker);
  yield true;
}
```

```java
case Buy(var ticker, var _) -> {
  System.out.println("Buying " + ticker);
  yield true;
}
```

```java
case DoubleTrade(Buy(var ticker, int _), Sell) -> ...
```

# Chapter 8 - Modularizing Your Java Applications

## Maven, Gradle, and Modularization

## Modules and the Benefits of Modularization

- clearly define the boundaries of subsystems
- thoroughly encapsulate the internals of modules or subsystems
- clarify dependencies at compile time and runtime
- make applications more secure
- easily validate architectural specifications related to dependencies
- provide stricter access control
- create smaller, targeted deployments

## Modularized Java

```terminal
java --list-modules
```

```terminal
ava.base@24
java.compiler@24
java.datatransfer@24
java.desktop@24
java.instrument@24
...
```

## Starting with a Legazy Application

## The space Subproject

### creatingmodules/spaceinfov1/space/src/main/java/space/SpaceStation.java

```java
package space

public interface SpaceStation {
  SpaceStation lookup();
}
```

### creatingmodules/spaceinfov1/space/src/main/java/space/SpaceStation.java

```java
package space;

public record SpaceStationInfo(Location location, List<String> occupants) {}
```

### creatingmodules/spaceinfov1/space/src/main/java/space/Location.java

```java
package space;

public record Location(double latitude, double longitude) {}
```

## The iss Subproject

### creatingmodules/spaceinfov1/iss/src/main/java/iss/ISSSpaceStation.java

```java
package iss;

public class ISSSpaceStation implements SpaceStation {

  public SpaceStationInfo lookup() {
    return new SpaceStation(
      new ISSLocation().lookupLocation(),
      new ISSPeople().lookupPeople());
  }
}
```

### creatingmodules/spaceinfov1/iss/src/main/java/iss/location/ISSLocation.java

```java
package iss.location;

public class ISSLocation {
  public Location lookupLocation() {
    //gets raw data from the iss-now URL and parses the JSON response
    //Please view the code from the book website for full listing
    //...
  }
}
```

### creatingmodules/spaceinfov1/iss/src/main/java/iss/location/ISSPeople.java

```java
package iss.people;

public class ISSPeople {
  public List<String> lookupPeople() {
    //gets raw data from the astros URL and parses the JSON response
    //Please view the code from the book website for full listin
    //...
  }
}
```

## The spaceclient Subproject

### creatingmodules/spaceinfov1/spaceclient/src/main/java/spaceclient/SpaceClient.java

```java
package spaceclient;

public class SpaceClient {
  public class void main(String[] args) {
    System.out.println("Please enter the space station you're interested in: ")

    try(var scanner = new Scanner(System.in)) {
      var spaceStationName = scanner.nextLine();

      if(!spaceStationName.equals("ISS")) {
        System.out.println("Space station with name %s not found". formatted(spaceStationName))
      } else {
        var issLocation = new ISSLocation();
        var location = issLocation.lookupLocation();
        System.out.println(
          "Current latitude and longitud of %s: (%g, %g)"
            .formatted(spaceStationName,
              location.latitude(),
              location.longitud())
        );

        System.out.println("Current occupants of %s: %s"
          .formatted(spaceStationName, String.join(", ", occupants)));
      }
    } catch(Exception ex) {
      System.out.println(ex.getMessage());
    }
  }
}
```

## Building and Running the Legacy Code

### creatingmodules/spaceinfov1/run.sh

```terminal
mvn package
mvn dependency:copy-dependencies

export DEPDIR=spaceclient/target/dependency
export DEPENDENCIES=$DEPDIR/space-1.0.jar:$DEPDIR/iss-1.0.jar:\
$DEPDIR/jackson-annotations-2.6.0.jar:$DEPDIR/jackson-databind-2.6.7.jar:\
$DEPDIR/jackson-core-2.6.7.jar

java -classpath spaceclient/target/spaceclient-1.0.jar:$DEPENDENCIES\
  spaceclient.SpaceClient
```

```terminal
Please enter the space station you're interested in:
ISS
Current latitude and longitude of ISS: (-22.6616, 159.263)
Current occupants of ISS: Oleg Kononenko, Nikolai Chub,
  Tracy Caldwell Dyson, Matthew Dominick, Michael Barratt,
  Jeanette Epps, Alexander Grebenkin, Butch Wilmore,
  Sunita Williams
```

## Perils of the Existing Design

## Modularizing the Space Station Application

## Modularizing the space Subproject

```terminal
.
|____iss
| |____...
|____pom.xml
|____run.sh
|____spaceclient
| |____...
|____space
| |____pom.xml
| |____src
| | |____test
| | | |____...
| | |____main
| | | |____java
| | | | |____module-info.java
| | | | |____space
| | | | | |____Location.java

| | | | | |____SpaceStationInfo.java
| | | | | |____SpaceStation.java
```

```java
module space.base {
  exports space;
}
```

## Modularizing the iss Subproject

```java
module iss.info {
  export iss;

  requires space.base;
  requires jackson.databind;
}
```

## Modularizing the spaceclient Subproject

```java
module space.client {
  requires space.base;
  requires iss.info;
}
```

```terminal
...
[ERROR] COMPILATION ERROR :
[INFO] -------------------------------------------------------------
[ERROR] .../SpaceClient.java:[4,11] package iss.location is not visible
(package iss.location is declared in module iss.info,
which does not export it)
[ERROR] .../SpaceClient.java:[5,11] package iss.people is not visible
(package iss.people is declared in module iss.info,
which does not export it)
[INFO] 2 errors
...
```

```java
public class SpaceClient {

  public static void main(String[] args) {
    System.out.priintln("Please enter the space station you're interested in: ")

    try(var scanner = new Scanner(System.in)) {
      var spaceStationName = scanner.nextLine();
      if(!spaceStationName.equals("ISS")) {
        System.out.println("Space station with name %s not found".formatted(spaceStationName));
      } else {
        var spaceStation = new ISSSpaceStation();
        var spaceStationInfo = spaceStation.lookup();

        System.out.println(
          "Current latitude and longitud of %s: (%g, %g)".formatted(
          spaceStationName,
          spaceStationInfo.location().latitude(),
          spaceStationInfo.location().longitude()));

        System.out.println("Current occupants of %s: %s".formatted(
          spaceStationName, String.join(", ", spaceStationInfo.occupants())));
      }
    } catch(Exception ex) {
      System.out.println(ex.getMessage());
    }
  }
}
```

```terminal
Please enter the space station you're interested in:
ISS
Current latitude and longitude of ISS: (-7.41650, 171.346)
Current occupants of ISS: Oleg Kononenko, Nikolai Chub,
  Tracy Caldwell Dyson, Matthew Dominick, Michael Barratt,
  Jeanette Epps, Alexander Grebenkin, Butch Wilmore, Sunita Williams
```

## Architectural Constraints Promoted by Modules

# Chapter 9 - Working with Modules

## Exploring the Module Metadata

```terminal
> jar -d -f jackson-annotations-2.6.0.jar
```

```terminal
No module descriptor found. Derived automatic module.

jackson.annotations@2.6.0 automatic
requires java.base mandated
contains com.fasterxml.jackson.annotation
```

```terminal
> jar -d -f iss-1.0.jar
```

```terminal
iss.info jar:file:...target/dependency/iss-1.0.jar!/module-info.class
exports iss
requires jackson.databind
requires java.base mandated
requires space.base
```

## Defininf APIs in a Modular Way

## Using Transitive for Exposing Third-Party Types

Here's the module descriptor for the iss.info module:

```java
module iss.info {
  export iss;

  requires space.base;
  requires jackson.databind;
}
```

And, here's the module descriptor for the space.client module:

```java
module space.client {
  requires.space.base;
  requires iss.info;
}
```

Remove the unnecessary burden:

```java
module iss.info {
  export iss;

  requires transitive space.base;
  requires jackson.databind;
}
```

```java
module space.client {
  requires iss.info;
}
```

## Using Transitive When Refactoring a Module

## Targeted Linking Using jlink

```terminal
<launcher>spaceclientapp=space.client/spaceclient.SpaceClient</launcher>
```

### multiplemodules/spaceinfov5/run.sh

```terminal
mvn package

contents of mod-jlink/target/maven-jlink/default
bin conf include legal lib release
contents of mod-jlink/target/maven-jlink/default/bin
java keytool spaceclientapp
```

### multiplemodules/spaceinfov5/run.sh

```terminal
echo "number of modules in the JRE java"
java --list-modules | wc -l
```

The output shows the number of modules that are part of the JDK

```terminal
number of modules in the JRE java
    69
```

### multiplemodules/spaceinfov5/run.sh

```terminal
echo "number of modules in our precious little java"
mod-jlink/target/maven-jlink/default/bin/java --list-modules | wc -l
```

The output of the prevoius command is show here:

```terminal
number of modules in our precious little java
    8
```

### multiplemodules/spaceinfov5/run.sh

```terminal
echo "modules in our precious little java"
mod-jlink/target/maven-jlink/default/bin/java --list-modules
```

Let's take a look at the output:

```terminal
modules in our precious little java
com.fasterxml.jackson.annotation@2.18.2
com.fasterxml.jackson.core@2.18.2
com.fasterxml.jackson.databind@2.18.2
iss.info
java.base@24
java.logging@24
space.base
space.client
```

### multiplemodules/spaceinfov5/run.sh

```terminal
echo "Running the targeted java"
mod-jlink/target/maven-jlink/default/bin/java \
    -m space.client/spaceclient.SpaceClient
```

We specify the module name and the main class name that we want to execute. The result of the execution is shown next:

```terminal
Running the targeted java
Please enter the space station you're interested in:
ISS
Current latitude and longitude of ISS: (50.7912, -112.560)
Current occupants of ISS: Oleg Kononenko, Nikolai Chub,
    Tracy Caldwell Dyson, Matthew Dominick, Michael Barratt,
    Jeanette Epps, Alexander Grebenkin, Butch Wilmore,
    Sunita Williams
```

### multiplemodules/spaceinfov5/run.sh

```terminal
echo "Running the launcher"
mod-jlink/target/maven-jlink/default/bin/spaceclientapp
```

The output from this easier option to execute is shown next:

```terminal
Running the launcher
Please enter the space station you're interested in:
ISS
Current latitude and longitude of ISS: (50.8094, -112.415)
Current occupants of ISS: Oleg Kononenko, Nikolai Chub,
    Tracy Caldwell Dyson, Matthew Dominick, Michael Barratt,
    Jeanette Epps, Alexander Grebenkin, Butch Wilmore,
    Sunita Williams
```

# Chapter 10 - Creating Plug-ins with ServiceLoader

## The Plug-in Architecture

## Defining a Specification Module

### serviceloader/softdrink/drinks/com/restaurants/products/Drink.java

```java
package com.restaurants.products;

public interface Drink {
  String getName();
  int getSize();

  default String getInfo() {
    return "%s [%d]ml".formatted(getName(), getSize());
  }
}
```

### serviceloader/softdrink/drinks/com/restaurants/healt/LowCalorie.java

```java
package com.restaurants.health;

import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolice;

@Retention(RetentionPolice.RUNTIME)
public @interface LowCalorie {
}
```

### serviceloader/softdrink/drinks/module-info.java

```java
module com.restaurants.drinks {
  exports com.restaurants.products;
  exports com.restaurants.health;
}
```

### serviceloader/softdrink/runbuild.sh

```terminal
/bin/rm -rf bin
mkdir -p bin/classes
mkdir -p bin/lib

java -d bin/classes `find drinks -name *.java`
jar -c -f bin/lib/com.restaurant.drinks.jar -C bin/classes .
/bin/rm -rf bin/classes/*
```

## Creating a Client Module

### serviceloader/softdrink/orders/com/restaurants/process/TakeOrder.java

```java
package com.restaurants.process;

import java.util.ServiceLoader;
import com.restaurants.products.Drink;

public class TakeOrder {
  public class void main(String[] args) {
    System.out.println ("We're ready to take your order");
    System.out.println ("What would you like?");

    var drinks = ServiceLoader.load(Drink.class);

    for(var drink : drinks) {
      System.out.println(drink.getInfo());
    }

    System.out.println("Please choose from the above.");
  }
}
```

### serviceloader/softdrink/orders/module-info.java

```java
module com.restaurants.orders {
  requires com.restaurants.drinks;

  uses com.restaurants.products.Drink;
}
```

```terminal
javac -d bin/classes -p bin/lib `find orders -name *.java`
jar -c -f bin/lib/com.restaurant.orders.jar -C bin/classes .
/bin/rm -rf bin/classes/*

echo "Running with no vendors"
java -p bin/lib \
  -m com.restaurants.orders/com.restaurants.process.TakeOrder
```

## Implementing a Plug-in

### serviceloader/softdrink/cokevendor/com/cokevendor/cocacola/Coke.java

```java
package com.cokevendor.cocacola;

import com.restaurants.products.Drink;

public class Coke implements Drink {
  public Coke() {
    System.out.println("creating " + this);
  }

  @Override
  public String getName() {
    return "Coke";
  }

  @Override
  public in getSize() {
    return 355;
  }
}
```

### serviceloader/softdrink/cokevendor/com/cokevendor/cocacola/DietCoke.java

```java
package com.cokevendor.cocacola;

import com.restaurants.products.Drink;
import com.restaurants.health.LowCalorie;

@LowCalorie
public class DietCoke implements Drink {
  public DietCoke() {
    System.out.println("creating " + this);
  }

  @Override
  public String getName() {
    return "Diet Coke";
  }

  @Override
  public in getSize() {
    return 355;
  }
}
```

### serviceloader/softdrink/cokevendor/module-info.java

```java
module com.cokevendor {
  requires com.restaurants.drinks;

  provides com.restaurants.products.Drink with
    com.cokevendor.cocacola.Coke,
    com.cokevendor.cocacola.DietCoke;
}
```

```terminal
javac -d bin/classes -p bin/lib `find cokevendor -name *.java`
jar -c -f bin/lib/com.cokevendor.jar -C bin/classes .
/bin/rm -rf bin/classes/*

echo "Running with coke vendor"
java -p bin/lib \
  -m com.restaurants.orders/com.restaurants.process.TakeOrder
```

Let's take a look at the output of the execution:

```terminal
Running with coke vendor
We're ready to take your order
What would you like?
creating com.cokevendor.cocacola.Coke@7adf9f5f
Coke [355]ml
creating com.cokevendor.cocacola.DietCoke@33c7353a
Diet Coke [355]ml
Please choose from the above.
```

## Implementing Additional Plug-ins

### serviceloader/softdrink/pepsivendor/com/pepsivendor/pepsicola/Pepsi.java

```java
package com.pepsivendor.pepsicola;

import com.restaurants.products.Drink;

public class Pepsi implements Drink {
  @Override
  public String getName() {
    return "Pepsi";
  }

  @Override
  return public int getSize() {
    return 355;
  }
}
```

### serviceloader/softdrink/pepsivendor/com/pepsivendor/pepsicola/DietPepsi.java

```java
package com.pepsivendor.pepsicola;

import com.restaurants.products.Drink;
import com.restaurants.health.LowCalorie;

@LowCalorie
public class DietPepsi implements Drink {
  private final int size;

  public DietPepsi(int size) {
    this.size = size;
  }

  public static DietPepsi provider() {
    return new DietPepsi(300);
  }

  @Override
  public String getName() {
    return "Diet Pepsi";
  }

  @Override
  public int getSize() {
    return size;
  }
}
```

### serviceloader/softdrink/pepsivendor/module-info.java

```java
module com.pepsivendor {
  requires com.restaurants.drinks;

  provides com.restaurants.products.Drink with
    com.pepsivendor.pepsicola.Pepsi,
    com.pepsivendor.pepsicola.DietPepsi;
}
```

```terminal
javac -d bin/classes -p bin/lib `find pepsivendor -name *.java`
jar -c -f bin/lib/com.pepsivendor.jar -C bin/classes .
/bin/rm -rf bin/classes/*

echo "Running with coke and pepsi vendors"
java -p bin/lib \
  -m com.restaurants.orders/com.restaurants.process.TakeOrder
```

```terminal
Running with coke and pepsi vendors
We're ready to take your order
What would you like?
Pepsi [355]ml
Diet Pepsi [300]ml
creating com.cokevendor.cocacola.Coke@1fb3ebeb
Coke [355]ml
creating com.cokevendor.cocacola.DietCoke@3e3abc88
Diet Coke [355]ml
Please choose from the above.
```

## Reloading the Implementations

```java
System.out.println("We're ready to take your order");
System.out.println("What would you like?");

var drinks = ServiceLoader.load(Drink.class);

for(var drink : drinks) {
  System.out.println(drink.getInfo());
}

System.out.println("Please choose from the above.");
System.out.println("");

System.out.println("Let's reiterate...");
for(var drink : drinks) {
  System.out.println(drink.getInfo());
}
```

```terminal
We're ready to take your order
What would you like?
Pepsi [355]ml
Diet Pepsi [300]ml
creating com.cokevendor.cocacola.Coke@1fb3ebeb
Coke [355]ml
creating com.cokevendor.cocacola.DietCoke@3e3abc88
Diet Coke [355]ml
Please choose from the above.

Let's reiterate...
Pepsi [355]ml
Diet Pepsi [300]ml
Coke [355]ml
Diet Coke [355]ml
```

```java
System.out.println("Let's reload and then reiterate...");
drinks.reload();

for(var drink : drinks) {
  System.out.println(drink.getInfo());
}
```

We saw the power of the ServiceLoader in terms of how it decouples the client code from the Implementations of the interface. It makes it easier to apply the Dependency Inversion Principle.

```terminal
Let's reload and then reiterate...
Pepsi [355]ml
Diet Pepsi [300]ml
creating com.cokevendor.cocacola.Coke@6ce253f1
Coke [355]ml
creating com.cokevendor.cocacola.DietCoke@53d8d10a
Diet Coke [355]ml
```

## Functional Style Iteration

```java
System.out.println("We're ready to take your order");
System.out.println("What would you like?");

ServiceLoader.load(Drink.class).stream()
  .map(ServiceLoader.Provider::get)
  .map(Drink::getInfo)
  .forEach(System.out::println);

System.out.println("Please choose from the above.");
System.out.println("");
```

```terminal
We're ready to take your order
What would you like?
Pepsi [355]ml
Diet Pepsi [300]ml
creating com.cokevendor.cocacola.Coke@3e3abc88
Coke [355]ml
creating com.cokevendor.cocacola.DietCoke@1b28cdfa
Diet Coke [355]ml
Please choose from the above.
```

```java
ServiceLoader.load(Drink.class).stream()
  .filter(provider ->
    provider.type().isAnnotationPresent(LowCalorie.class))
  .map(ServiceLoader.Provider::get)
  .map(Drink::getInfo)
  .forEach(System.out::println);

System.out.println("Please choose from the above.");
System.out.println("")
```

```terminal
We're ready to take your order
What would you like from these low calorie drinks?
Diet Pepsi [300]ml
creating com.cokevendor.cocacola.DietCoke@4769b07b
Diet Coke [355]ml
Please choose from the above.
```
