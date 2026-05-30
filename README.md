# seg3503_playground


pour execter java/junit dans windows PowerShell:
- javac -d out src\Newmath.java src\Main.java
- javac -cp ".;lib\junit-platform-console-standalone-1.7.1.jar;out" -d out test\NewmathTest.java
- java -jar lib\junit-platform-console-standalone-1.7.1.jar --class-path out --scan-class-path

pour executer elixir dans windows PowerShell : 
- mix.bat test