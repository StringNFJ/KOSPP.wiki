Example of KOSPP code:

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
				set numList to value.
			}
		}
		private numList = list().
		public pubvar.
		public class1()
		{
			set a to "greg.  is,  (me)".
			set nums to list(1,2,3).
			print func1(2,3).
		}
		public func1(n1,n2)
		{
			set pubvar to n1*n1.
			set nums to 0. 
			set nums to pubvar.
			return addNums(n1,n2).
		}
		public printNums()
		{
			set a to nums.		
			print "numList: " + numList.
			print "nums: " + nums.
			print "a: " + a.
			
		}
		private addNums(pn1,pn2)
		{
			return pn1+pn2.
		}
	}