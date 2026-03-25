`Преобразование строки в массив символов`  
  
    void setup() {
	    Serial.begin(9600);
	    String s1 = "String text";
	    char buf[30];
	    s1.toCharArray(buf,6);
	    Serial.println(buf);
	    s1.toCharArray(buf,s1.length());
	    Serial.println(buf);
    }
      
    void loop() {
    	
    }