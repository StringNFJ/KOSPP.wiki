Compiled code example:

	//Constructor
	global class1 is _class@.

	function _class
	{
		//Class lexicon
		set class to lexicon().
		set class["nums"]  to lexicon(
		"get", _getnums@:bind(class),
		"set", _setnums@:bind(class)
		).
		set class["pubvar"] to "".
		set class["func1"] to func1@:bind(class).
		set class["printNums"] to printNums@:bind(class).
		class["_"] to lexicon(
		"numList", list(),
		"addNums", addNums@:bind(class)
		).
		set this to class.
		//Do not edit the code above here unless you know what you doing!!!
		//User constructor code@!$

		set a to "greg.  is,  (me)".
		this["nums"]["set"](list(1,2,3)).
		print func1(2,3).
		return this.
	}
	//Properties
	function _getnums
	{
		parameter this.
		return this["_"]["numList"].
	}
	function _setnums
	{
		parameter this, value.
		set this["_"]["numList"] to value.
	}
	//public functions
	function func1
	{
		parameter this, n1, n2.
		set this["pubvar"] to n1*n1.
		this["nums"]["set"](0).
		 this["nums"]["set"](this["pubvar"]).
		return addNums(n1,n2).
	}
	function printNums
	{
		parameter this.
		set a to this["nums"]["get"]().
		print "numList: " + this["_"]["numList"].
		print "nums: " + this["nums"]["get"]().
		print "a: " + a.
	}
	//private functions
	function addNums
	{
		parameter this, pn1, pn2.
		return pn1+pn2.
	}
