Conditions of Singleton Design Pattern:
<br/>
1.SINGLE INSTANCE AS PRIVATE & STATIC
<br/>`
	Example: private static DatabaseCon obj ;
`<br/>
2.CONSTRUCTOR IS PRIVATE
<br/>`
	Example: private DatabaseCon() {}
`<br/>
3.METHOD THAT RETURNS SINGLE INSTANCE AS PUBLIC & STATIC
<br/>`
	Example: public static DatabaseCon getInstance() { ... }
`<br/>

Check this Java Class implemented with Singleton Pattern:
<br/>
https://github.com/zahid19/android-study-guide/tree/master/SingletonExampleJava