# [namespace VeryEpicEventPlugin.Utilities.MEC.EasyInheritance;](https://github.com/Saskyc/SlProcess/blob/master/VeryEpicEventPlugin/Utilities/MEC/EasyInheritance/EasyOwnedInheritance.cs)

Generic TSelf: This generic (EasyOwnedInheritance<TSelf> where TSelf : EasyOwnedInheritance<TSelf>) makes sure if we make class for example test:
public class Test : EasyOwnerInheritance<Test>
that it will make sure Test must inherit from EasyOwnerInheritance.

EasyOwnedInheritance is class that will go through every type in assembly and check if it inherits from TSelf, if yes it will go and make instance of it.