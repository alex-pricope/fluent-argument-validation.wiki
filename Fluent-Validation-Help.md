# Welcome to the fluent-argument-validation

### !!!Updated in 0.9.2 - Breaking change - renamed 2 functions that had a spelling mistake!!!
```C#
value.Check().IsGreaterThen(X) -> value.Check().IsGreaterThan(X)
value.Check().IsLessThen(X) -> value.Check().IsLessThan(X)
```

This project is an attempt to help developers do argument validation easier. It supports the following types
* String
* Object
* Numeric types: int/uint, long/ulong, decimal, short/ushort, float, byte/sbyte, double
* Collections (IEnumerable)
* Dictionaries (IDictionary)
* DateTime 

Also it supports the following _nullable_ types
* DateTime (Not fully implemented)
* Numeric types: int/uint, long/ulong, decimal, short/ushort, float, byte/sbyte, double (Not fully implemented)

If the condition (or chain of conditions - read below) is not met, it will throw an **ArgumentOutOfRangeException** (subject to change)

## Basic Usage
After importing the project, the _Check()_ method will expose the type specific inner methods. All the methods are type specific (for each type possible checks please check below)

Given a class with a method called SomeNumericFunction that has the below input, a simple example of different usages can be (using numeric): 

```C#
  private void SomeNumericFunction(int inputNumber)
        {
            inputNumber.Check().IsBetween(1, 10);
            inputNumber.Check().IsPositive();
            inputNumber.Check().IsNegative();
            inputNumber.Check().IsGreaterThan(0);
            inputNumber.Check().IsLessThan(10);
        }
```
## Method Chains
The project supports method chains for advanced scenarios called _Criterias_ 
The available criteria are (subject to change)
* And()

These criterias can be used for advanced scenarios like below:

```C#
        private void SomeStringFunction(string inputString)
        {
            inputString.Check().IsNotEmpty().And.LengthBetween(20, 30);

            inputString.Length.Check().IsPositive()
                .And.IsGreaterThan(30);
        }

        private void SomeObjectFunction(object inputObject)
        {
            inputObject.Check().IsNotNull()
                .And.IsReferenceType();
        }

        private void SomeCollectionFunction(List<string> collection)
        {
            collection.Check().HasValues()
                .And.LengthBetween(20, 30);
        }
```
## Numeric Variations
This is the same for all numeric types: int/uint, long/ulong, decimal, float, short/ushort, byte/sbyte, double
The full list of numeric first level variations is: 

```C#
        private void SomeNumericFunction(int inputNumber)
        {
            inputNumber.Check().IsBetween(x, y);
            inputNumber.Check().IsPositive();
            inputNumber.Check().IsNegative();
            inputNumber.Check().IsGreaterThan(x);
            inputNumber.Check().IsLessThan(x);
        }
```
## Object Variations
The full list of first level variations is:

```C#
private void SomeObjectFunction(object inputObject)
        {
            inputObject.Check().IsNotNull();
            inputObject.Check().IsReferenceType();
            inputObject.Check().IsOfType(typeof(string));
            inputObject.Check().IsValueType();
        }
```
## IEnumerable Variations

```C#
 private void SomeCollectionFunction(List<string> collection)
        {
            collection.Check().HasValues();
            collection.Check().IsNotEmpty();
            collection.Check().LengthBetween(x, y);
            collection.Check().MaximumLength(x);
            collection.Check().IsNotNull();
            collection.Check().IsNotNullOrEmpty();
            collection.Check().MinimumLength(x)
        }
```
## DateTime Variations

```C#
 private void SomeDateTimeFUnction(DateTime inputDateTime)
        {
            inputDateTime.Check().IsBetween(DateTime.UtcNow, DateTime.UtcNow.AddDays(2));
            inputDateTime.Check().IsValid();
            inputDateTime.Check().IsGreaterThan(DateTime.UtcNow);
            inputDateTime.Check().IsLessThan(DateTime.UtcNow);
        }

```

## IDictionary Variations

```C#
private void SomeDictionaryMethod(IDictionary<int, int> inputDictionary)
        {
            inputDictionary.Check().HasValue();
            inputDictionary.Check().IsNotEmpty();
            inputDictionary.Check().IsNotNull();
            inputDictionary.Check().IsNotNullOrEmpty();
            inputDictionary.Check().KeysCountBetween(x, y);
            inputDictionary.Check().MaximumKeysCount(x);
            inputDictionary.Check().MinimumKeysCount(x);
        }
```
## NUGET package
* The package is now available on nuget.org: https://www.nuget.org/packages/Fluent.Argument.Validation/
* Use the package manager console or window to add the helper into your project.
* **Current version: 0.9.1**