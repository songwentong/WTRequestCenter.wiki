遇到需要队列请求，又不知道先后的话这样处理

```objective-C
@interface ViewController ()
@property (nonatomic, strong) WTURLRequestOperation *myOperation;
@end
@implementation ViewController
-(void)request{
self.myOperation = [WTRequestCenter testGetWithURL:@"http://www.sina.com.cn"
                                        parameters:nil
                                          finished:^(NSURLResponse *response, NSData *data) {
                                                  NSLog(@"----------finish--------");
                                              }failed:nil];
                                            
    [self.myOperation cancel];
    self.myOperation = [WTRequestCenter testGetWithURL:@"http://www.sina.com.cn"
                                            parameters:nil
                                              finished:^(NSURLResponse *response, NSData *data) {
                                                  NSLog(@"----------finish--------");
                                              } failed:nil];
}
@end
```