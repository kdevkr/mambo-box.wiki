- StandardMultipartFile은 FileCopyUtils의 copyToByteArray를 사용한다.
- FileCopyUtils.copyToByteArray와 StreamUtils.copyToByteArray 는 사실 상 같다.
- apache commons-io의 IOUtils.copyLarge
- aws sdk의 [IoUtils.toByteArray](https://github.com/aws/aws-sdk-java-v2/blob/master/utils%2Fsrc%2Fmain%2Fjava%2Fsoftware%2Famazon%2Fawssdk%2Futils%2FIoUtils.java)

MultipartFile.getBytes 와 StreamUtils.copyToByteArray 는 스트림의 바이트 배열을 한번에 로드하므로 바이너리 크기에 따라 OOM 위험도가 높다.

파일 크기가 큰 경우 IOUtils.copyLarge 와 IoUtils.toByteArray 처럼 버퍼를 이용하도록 구현된 것을 사용하면 좋다. 만약, 바이트 배열로 가져와야하는 경우라면 여유 메모리가 부족한 경우 OOM 이슈는 벗어날 순 없다.


