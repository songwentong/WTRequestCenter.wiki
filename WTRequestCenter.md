遇到需要队列请求，又不知道先后的话这样处理

```objective-C
@interface ViewController ()
@property (nonatomic, strong) WTRequestFinishedBlock responseBlock;
@end
@implementation ViewController
__weak ViewController *weakSelf = self;
    self.responseBlock = ^(NSURLResponse *response, NSData *data) {
        if (weakSelf) {
            __strong ViewController *strongSelf = weakSelf;
            // do anything;
        }
    };
@end
```