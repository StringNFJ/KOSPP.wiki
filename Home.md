KOSpp is a compiler that will take object oriented code and convert it to KOS code.
Example of KOSpp code:

    class class1
   
    {
	property nums
	{
		get
		{
			return numList.
		}
		set
		{
			numList = value.
		}
	}
	private numList = list().
	public pubvar.
	public class1()
	{
		set a to "greg.  is,  (me)".
		print func1(2,3).
	}
	public func1(n1,n2)
	{
		set n1 to n1*n1.
		return addNums(n1,n2).
	}
	public printNums()
	{
		print numList.
	}
	private addNums(n1,n2)
	{
		return n1+n2.
	}
    }
Is converted to:
		//Constructor
		global class1 is _class1@.

		function _class1
		{
		//Class lexicon
			set class1 to lexicon(
			"nums",lexicon(
				"get",_getnums@:bind(class)
				,"set",_setnums@:bind(class)
				),
			"pubvar","",
			"func1",func1@:bind(class),
			"printNums",printNums@:bind(class),
			"_",lexicon(
				"numList",list(),
				"addNums",addNums@:bind(class)
				)
			)
				set this to class
		//Do not edit the code above here unless you know what you doing!!!
		//User constructor code

		set a to "greg.  is,  (me)".
		print func1(2,3).
		}
		//Properties
		function _getnums
		{
		parameter this.
		return numList.
		}
		function _setnums
		{
		parameter this, value.
		numList = value.
		}
		//public functions
		function func1
		{
		parameter this, n1, n2.
		set n1 to n1*n1.
		return addNums(n1,n2).
		}
		function printNums
		{
		parameter this.
		print numList.
		}
		//private functions
		function addNums
		{
		parameter this, n1, n2.
		return n1+n2.
		}
The it can be run in KOS like this:

		run class1.
		set a to class1().
		set b to class1().
		a[nums]["set"](list("a1","a3","a4")).
		b[nums]["set"]list("b4","b2")).

		print a[nums]["get"]().
		print b[nums]["get"]().

		a["func1"](1,2).
