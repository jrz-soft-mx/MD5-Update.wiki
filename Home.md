# MD5-Update Files Dependences.
MD5-Updae
## Index.php
<?php
/*
╔════════════════════════════════╗
║   © JRZ Soft Mx | MD5 Update   ║
╚════════════════════════════════╝
*/
$_dat = array();
$_dir=new RecursiveDirectoryIterator(".");
foreach (new RecursiveIteratorIterator($_dir) as $_itm) {
	$_fil = str_replace(".".DIRECTORY_SEPARATOR, "", $_itm);
	if(!is_dir($_fil) && $_fil != "index.php"){		
		$_dat[]=array('StrFil' => "$_fil", 'StrMd5' => strtoupper(md5_file($_fil)), 'lonSiz' => filesize($_fil));
	}
}
echo json_encode($_dat, JSON_UNESCAPED_UNICODE);
?>

//C# Code For Update
string strUrl = "http://yourdomain.com/app/";
if (MD5Update.MD5Update.Check(strUrl, true))
{
Process.Start(AppDomain.CurrentDomain.BaseDirectory + @"updt.exe", AppDomain.CurrentDomain.FriendlyName + " " +     Process.GetCurrentProcess().ProcessName);
}