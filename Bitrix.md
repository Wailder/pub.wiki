`Получить ID свойства по его CODE`  
  
    public static function GetPropertyID($code,$iblockID = false)
    {
	    $rsProperty = \Bitrix\Iblock\PropertyTable::getList(array(
		    'filter' => array('IBLOCK_ID' => $iblockID,'=CODE' => $code),
		    'select' => array('ID','CODE'),
	    ));
	    while ($arProperty = $rsProperty->fetch()) {
		    return $arProperty['ID'];
	    }
    }
