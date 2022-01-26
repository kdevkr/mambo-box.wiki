```java
public class SmsTests {

    public static void main(String[] args) {
        AwsBasicCredentials awsBasicCredentials = AwsBasicCredentials.create("AccessKey", "SecretKey");
        StaticCredentialsProvider credentialsProvider = StaticCredentialsProvider.create(awsBasicCredentials);
        SnsClient snsClient = SnsClient.builder().credentialsProvider(credentialsProvider).region(Region.AP_NORTHEAST_1).build();

        pubTextSMS(snsClient, "Hello", "샌드박스 등록된 전화번호");
    }


    public static void pubTextSMS(SnsClient snsClient, String message, String phoneNumber) {
        try {
            PublishRequest request = PublishRequest.builder()
                    .message(message)
                    .phoneNumber(phoneNumber)
                    .build();

            PublishResponse result = snsClient.publish(request);
            System.out.println(result.messageId() + " Message sent. Status was " + result.sdkHttpResponse().statusCode());

        } catch (SnsException e) {
            System.err.println(e.awsErrorDetails().errorMessage());
            System.exit(1);
        }
    }
}
```