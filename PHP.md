`Замена "" на «»`  
  
    public static function replaceAllQuotes($text) {
	    $open = true;
	    return preg_replace_callback('/"/', function($matches) use (&$open) {
		    $result = $open ? '«' : '»';
		    $open = !$open;
		    return $result;
	     }, $text);
    }