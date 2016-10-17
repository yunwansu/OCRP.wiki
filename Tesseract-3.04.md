### Tesseract 설치 ###
 터미널창에 다음을 입력한다.

```
sudo apt-get install tesseract-ocr

```
설치가 된다면 언어 트레이닝 데이터를 다운로드 해야한다. Tesseract의 언어 트레이닝 데이터 디렉터리인 /usr/share/tesseract-ocr/tessdata로 이동하여 다음을 입력한다.


```
cd /usr/share/tesseract-ocr/tessdata
sudo wget https://github.com/tesseract-ocr/tessdata/raw/master/kor.traineddata
```
### Tesseract 한글 테스트 ###
테스트를 하기위해서는 우선 한글샘플이미지가 있어야한다. 무료로 가져올수 있는 간단한 한글 샘플을 다운로드한다.

그후 다음과 같이 입력한다.

```
tesseract images.png output -l kor
cat output.txt
```
tesseract 이미지파일명 출력파일명 언어 순서이다.
만약 영어와 한글이 혼합되어있다면 다음과 같이 쓸 수 있다.

```
tesseract images.png output -l kor+eng
```
### Tess4j사용하기 ###
Tesseract는 llibtesseract를 이용하여 개발을 한다.
 하지만 libtesseract는 c/c++ api로 빌드 되었기 때문에 java로 작성된 wrapper를 사용해야 한다.

라이브러리를 받기 위해 search.maven.org에서 tess4j를 검색하여 라이브러리를 복사한다.
build.sbt에 라이브러리 종속성에 붙여넣기 한 후 샘플코드를 작성한다.

```
import java.io.File
import net.sourceforge.tess4j._

class TesseractExample {
    val imageFile:File = new File("/home/yunwansu/test_sample.png");
    val instance:ITesseract = new Tesseract();  // JNA Interface Mapping    
    //val instance:ITesseract = new Tesseract1(); // JNA Direct Mapping
    instance.setDatapath("/usr/share/tesseract-ocr/tessdata")
    instance.setLanguage("kor")
    try {
      val result:String = instance.doOCR(imageFile);
      System.out.println(result);
    } catch  {
      case e:TesseractException => System.err.println(e.getMessage());
    }
}
```
