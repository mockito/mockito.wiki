I have tried to mock the blow class but still failed 
https://github.com/mockito/mockito/wiki/What%27s-new-in-Mockito-2
@Mck...HtpConnetion mockConnection..
@before (){
MockAnntion(this);
}
@Test..
       URl url = Mock(URL.class)
      when(url.openConnection).returnThan(mockConnection);

//////////////////////////////////////////////////////////////////
public final class MyConnection {
private MyConnection(){}
public static HttpURLConnection getConnection(String targetURL ) {

URL url = null;
HttpConnection connection = null;

try {
  url = new URL(targetURL);

  connection = (HttpConnection) url.openConnection();
}
}
}