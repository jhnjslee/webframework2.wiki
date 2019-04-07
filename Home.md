안녕하십니까. 이번 1차과제를 실시한 1491063 이정훈이라고 합니다.
일단 이 프로그램은 아쉽게도 실행이 제대로 되지 않았습니다.
교수님의 강의를 따라하는 동안에도 버전이 맞지않았던 문제들고 mysql 연동시
timezone 문제 아파치 톰캣의 로컬주소 문제등 수 많은 프로그램상의 오류로 시간이 너무 오래걸린것이 큰 문제 였던것 같습니다.
끝까지 제대로 하지 못한점 양해 부탁드립니다. 심지어 깃허브에 commit 하는순간 기존의 코드가 모두 날라가버렸습니다.
아예 폴더 자체가 이동하여 버린것 같습니다. 이미지 또한 resources에 있으나 <link 태그의 문제인지 제대로 출력이 되지않는 문제가 있습니다.


일단 Spring 과 MVC 의 개념이 익숙치 않아서 많이 해맨점도 있지만 이 과제를 통해서 많이 익히고 배웠습니다.
home.jsp 의 디자인을 bootstrap으로 가져와 웹페이지를 만드는데 더욱더 편리하게 할 수 있었다. example이 여러가지 있었지만
실습에서 Cousrel 이라는 예제를 사용하여 사용하였다. 화면을 슬라이드 하면서 작동하는 페이지인데 주로
홈쇼핑에서 볼 수 있는 모습이라 신기하다. 그리고 URL을 Get/Post 방식을 통하여 
product.jsp로 이동할 수 있다. 이 화면에서는 productcontroller에서 부르는 DAO -> Service를 이용하여
Mysql의 데이터를 불러올 수 있다. jdbc와의 연동이 중요한데 여기서 pom.xml의 버전의 확인이 필수이다. 이 부분에서 꾀나 고생하였습니다.
Mysql에서의 객체의 키값이 자바의 코드에서의 키값과 같아야 한다는 점도 중요한 포인트입니다.
또한 bootstrap외에 FontAwesome 등 오픈소스를 이용하여 새로운 아이콘등을 사용할 수 있습니다.
이러한 방식으로 웹프레임워크에서는 웹을 보다 쉽고 완벽하게 만들 수 있습니다.

이미지는 Issues에 업로드 하였습니다.

![](<img width="796" alt="eStore" src="https://user-images.git5993-11e9-8a40-df6hubusercontent.com/31850654/55685592-16da9880-447c96f5c.PNG">)

![](<img width="791" alt="products" src="https://user-images.githubusercontent.com/31850654/55685599-1cd07980-5993-11e9-80bf-423a2a75ed50.PNG">)

![](<img width="753" alt="실패" src="https://user-images.githubusercontent.com/31850654/55685603-1e9a3d00-5993-11e9-8f20-1387cb28a06f.PNG">)

