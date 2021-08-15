MD5-Updae

//C# Code For Update
string strUrl = "http://yourdomain.com/app/";

if (MD5Update.MD5Update.Check(strUrl, true))

{

Process.Start(AppDomain.CurrentDomain.BaseDirectory + @"updt.exe", AppDomain.CurrentDomain.FriendlyName + " " +     Process.GetCurrentProcess().ProcessName);

}