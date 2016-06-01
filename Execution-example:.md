Execution example:

		run class1.
		set a to class1().
		set b to class1().
		a["nums"]["set"](list("a1","a3","a4")).
		b["nums"]["set"](list("b4","b2")).

		print a["nums"]["get"]().
		print b["nums"]["get"]().

		a["func1"](1,2).


