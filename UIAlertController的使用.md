`UIAlertController`继承自`UIViewController`，用以向用户显示提醒信息。`UIAlertController`同时替换了`UIAlertView`和`UIAlertSheet`。

警报控制器（`UIAlertController`）有**警告框**（`Alert View`）和**操作表**（`Action Sheet`）两种形式。`Alert View`和`Action Sheet`虽然呈现样式不同，但创建步骤一样。步骤如下：

1. 创建`UIAlertContorller`
2. 创建并向警报控制器添加按钮
3. 显示`UIAlertContorller`

下面通过创建一个demo来学习一下。

打开Xcode，创建新的工程。选择**iOS**一栏下的**Application**中的**Single View Application**模板，点击*Next*。在**Product Name**中填写**AlertController**，点击*Next*，选择文件存放位置，点击*Create*创建工程。

打开刚创建工程的*storyboard*，在*storyboard*中自上而下依次添加以下控件，内容为`UIAlertControllerStyleAlert`的`UILabel`，标题为`Show Alert`的`UIButton`，标题为`Login Alert`的`UIButton`，内容为`UIAlertControllerStyleAlert`的`UILabel`，标题为`Action Sheet`的`UIButton`。如下图：

![storyboard](images/AlertControllerStoryboard.png)

把`UIButton`拖拽到`ViewController.m`的接口部分，类型为`IBAction`。完成后代码如下：

```
#import "ViewController.h"

@interface ViewController ()

- (IBAction)showAlertView:(UIButton *)sender;
- (IBAction)showLoginAlertView:(UIButton *)sender;
- (IBAction)showActionSheet:(UIButton *)sender;

@end
```

#### 简单对话框样式

##### 1.创建警报控制器

创建`UIAlertContorller`非常简单，不需要设置代理、不需要指定按钮。下面先在`showAlertView: `方法中，创建`UIAlertContorller`。

```
- (IBAction)showAlertView:(UIButton *)sender
{
    // 1.创建UIAlertController
    UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"Alert Title"
                                                                             message:@"The message is ..."
                                                                      preferredStyle:UIAlertControllerStyleAlert];
}
```

这里的`preferredStyle: `参数为`UIAlertControllerStyleAlert`，创建`Action Sheet`样式时这里的参数为`UIAlertControllerStyleActionSheet`。

##### 2.添加按钮

使用`actionWithTitle: style: handler: `方法创建`UIAlertAction`对象，之后把对象添加到警报控制器。

`UIAlertAction`对象由标题、样式和用户单击该按钮时运行的代码块三部分组成。`UIAlertActionStyle`有三种样式，样式一`UIAlertActionStyleCancel`，用于取消操作、不作任何修改，就是常见的**取消**按钮；样式二`UIAlertActionStyleDefault`，按钮的默认样式；第三种是`UIAlertActionStyleDestructive`，用于会对数据进行更改或删除的操作，这种样式的标题会自动使用红色显示。

在`showAlertView: `方法中添加**Cancel**按钮和**OK**按钮。

```
- (IBAction)showAlertView:(UIButton *)sender
{
    ...
    // 2.创建并添加按钮
    UIAlertAction *okAction = [UIAlertAction actionWithTitle:@"OK" style:UIAlertActionStyleDefault handler:^(UIAlertAction * _Nonnull action) {
        NSLog(@"OK Action");
    }];
    UIAlertAction *cancelAction = [UIAlertAction actionWithTitle:@"Cancel" style:UIAlertActionStyleCancel handler:^(UIAlertAction * _Nonnull action) {
        NSLog(@"Cancel Action");
    }];

    [alertController addAction:okAction];           // A
    [alertController addAction:cancelAction];       // B
}
```

##### 3.显示`UIAlertContorller`

最后，显示`UIAlertContorller`。

```
- (IBAction)showAlertView:(UIButton *)sender
{
    ...
    // 3.呈现`UIAlertContorller`
    [self presentViewController:alertController animated:YES completion:nil];
}
```

在视图控制器中显示如下：

![AlertView](images/AlertControllerAlertDefault.png)

把上面`addAction: `顺序改变，运行app，你会发现`Alert View`中按钮顺序不变。当`Alert View`样式中有**Cancel**按钮时，**Cancel**按钮总是显示在左侧，与添加按钮的顺序无关。

在`showAlertView: `方法中再添加一个`UIAlertActionStyleDestructive`样式的**Reset**按钮。

```
- (IBAction)showAlertView:(UIButton *)sender
{
    ...
    UIAlertAction *resetAction = [UIAlertAction actionWithTitle:@"Reset" style:UIAlertActionStyleDestructive handler:^(UIAlertAction * _Nonnull action) {
        NSLog(@"Reset Action");
    }];
    [alertController addAction:resetAction];        // C
    [alertController addAction:okAction];           // A
    [alertController addAction:cancelAction];       // B
    ...
}
```

在视图控制器中显示如下：

![Destructive](images/AlertControllerDestructive.png)

当`alert`中存在一个或两个按钮时，按钮会水平排布；按钮大于两个时会像`Action Sheet`那样竖列展示。把上面`addAction: `顺序改变为B、A、C，运行app，视图控制器显示如下：

![AlertBAC](images/AlertControllerBAC.png)

可以看到上面只要有`UIAlertActionStyleCancel`样式的按钮，该按钮总是在最底部，其他按钮顺序由添加顺序决定。如果包含`UIAlertActionStyleDestructive`样式的按钮，建议第一个添加，以便在第一个位置显示。每一个警报控制器只能包含一个**Cancel**按钮，如果你添加了两个或多个，在运行时会抛出`NSInternalInconsistencyException`的异常。

#### 登录文本框

`UIAlerController`的另一个用途是我们可以向警报中添加任意数量的`UITextField`对象，并使用`UITextField`的配置选项。将`UITextField`文本添加到警报控制器，添加后会执行添加方法中的块，该块可以用于处理文本框中的字符串。

为了创建一个常见登录框，我们为警报控制器添加两个文本框。每一个文本框添加合适的占位符提示需要输入文本信息，为输入密码的文本框启用安全文本以确保密码安全。更新后的`showLoginAlertView: `代码如下：

```
- (IBAction)showLoginAlertView:(UIButton *)sender
{
    // 1.创建UIAlertController
    UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"Login"
                                                                             message:@"Enter Your Account Info Below"
                                                                      preferredStyle:UIAlertControllerStyleAlert];
    
    // 2.1 添加文本框
    [alertController addTextFieldWithConfigurationHandler:^(UITextField * _Nonnull textField) {
        textField.placeholder = @"username";
    }];
    [alertController addTextFieldWithConfigurationHandler:^(UITextField * _Nonnull textField) {
        textField.placeholder = @"password";
        textField.secureTextEntry = YES;
    }];
}
```

继续在`showLoginAlertView: `方法中添加**Cancel**按钮和**OK**按钮，在点击**Login**按钮时获取账号和密码文本框内中的文本并输出到控制台。

```
- (IBAction)showLoginAlertView:(UIButton *)sender
{
    ...
    // 2.2  创建Cancel Login按钮
    UIAlertAction *cancelAction = [UIAlertAction actionWithTitle:@"Cancel" style:UIAlertActionStyleCancel handler:^(UIAlertAction * _Nonnull action) {
        NSLog(@"Cancel Action");
    }];
    UIAlertAction *loginAction = [UIAlertAction actionWithTitle:@"Login" style:UIAlertActionStyleDefault handler:^(UIAlertAction * _Nonnull action) {
        UITextField *userName = alertController.textFields.firstObject;
        UITextField *password = alertController.textFields.lastObject;
        
        // 输出用户名 密码到控制台
        NSLog(@"username is %@, password is %@",userName.text,password.text);
    }];
}
```

上面的代码中，警报控制器中的`UITextField`数组中文本框的顺序由添加的顺序决定，在警报控制器中显示的顺序也是由添加的顺序决定。所以一定要先添加用户名文本框，后添加密码文本框。

最后添加按钮，显示警报控制器。

```
- (IBAction)showLoginAlertView:(UIButton *)sender
{
    ...
    // 2.3 添加按钮
    [alertController addAction:cancelAction];
    [alertController addAction:loginAction];
    
    // 3.显示警报控制器
    [self presentViewController:alertController animated:YES completion:nil];
}
```

现在运行app，在`username`文本框中输入`pro648`，`password`文本框内输入`x`，点击**Login**按钮，控制台输出如下：

```
username is pro648, password is x
```

一般我们都会对用户名、密码位数进行限制，在不符合最小位数前应该禁用**Login**按钮。我们可以通过为文本框添加一个`UIControllEventEditingChanged`响应事件，当用户名和密码符合最小位数时启用**Login**按钮。记得在添加按钮前先禁用按钮。更新后代码如下：

```
- (IBAction)showLoginAlertView:(UIButton *)sender
{
    ...
    // 2.1 添加文本框
    [alertController addTextFieldWithConfigurationHandler:^(UITextField * _Nonnull textField) {
        textField.placeholder = @"username";
        
        [textField addTarget:self action:@selector(alertUserNameDidChange:) forControlEvents:UIControlEventEditingChanged];     // 添加响应事件
    }];
    [alertController addTextFieldWithConfigurationHandler:^(UITextField * _Nonnull textField) {
        textField.placeholder = @"password";
        textField.secureTextEntry = YES;
        
        [textField addTarget:self action:@selector(alertPasswordDidChange:) forControlEvents:UIControlEventEditingChanged];     // 添加响应事件
    }];
    
    ...
    // 2.3 添加按钮
    loginAction.enabled = NO;   // 禁用Login按钮
    [alertController addAction:cancelAction];
    [alertController addAction:loginAction];
    ...
}

- (void)alertUserNameDidChange:(UITextField *)sender
{
    UIAlertController *alertController = (UIAlertController *)self.presentedViewController;
    
    if (alertController)
    {
        UITextField *userName = alertController.textFields.firstObject;
        UIAlertAction *loginAction = alertController.actions.lastObject;
        loginAction.enabled = userName.text.length > 3;     // 用户名必须大于三位
    }
}

- (void)alertPasswordDidChange:(UITextField *)sender
{
    UIAlertController *alertController = (UIAlertController *)self.presentedViewController;
    
    if (alertController)
    {
        UITextField *password = alertController.textFields.lastObject;
        UIAlertAction *loginAction = alertController.actions.lastObject;
        loginAction.enabled = password.text.length > 6;     // 密码必须大于六位
    }
}
```

> `UIAlertController`中的`textFields`和`actions`均是数组类型，第一个添加的对象index为`0`。之后按照添加的顺序index依次加一，虽然前面说到**Cancel**按钮的显示顺序不符合添加顺序，但**Cancel**按钮的index由添加的顺序决定。你可以根据`username`一项字符串长度来禁用**Login**按钮进行测试。

现在只有在用户名大于三位、密码大于六位时，**Login**按钮才可以点击。

![Login](images/AlertControllerLogin.png)

#### Action Sheet

操作表经常用于为用户提供一组选择选项。警告框经常以模态形式呈现，而操作表由设备尺寸决定呈现形式，在iPhone上，操作表由底部滑出，在iPad上，操作表经常以弹出框形式出现。

创建操作表的方法与警告框类似，唯一不同在于`preferredStyle: `参数的选择。在`showActionSheet: `方法中创建操作表。

```
- (IBAction)showActionSheet:(UIButton *)sender
{
    // 1.创建UIAlertController
    UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"Action Sheet"
                                                                             message:@"Deleted data can't be restored"
                                                                      preferredStyle:UIAlertControllerStyleActionSheet];
}
```

下面创建并添加按钮，最后呈现警报控制器。

```
- (IBAction)showActionSheet:(UIButton *)sender
{
    ...
    // 2.1 创建按钮
    UIAlertAction *deleteAction = [UIAlertAction actionWithTitle:@"Delete" style:UIAlertActionStyleDestructive handler:^(UIAlertAction * _Nonnull action) {
        NSLog(@"Delete Action");
    }];
    UIAlertAction *cancelAction = [UIAlertAction actionWithTitle:@"Cancel" style:UIAlertActionStyleCancel handler:^(UIAlertAction * _Nonnull action) {
        NSLog(@"Cancel Action");
    }];
    
    // 2.2 添加按钮
    [alertController addAction:deleteAction];
    [alertController addAction:cancelAction];
    
    // 3.显示警报控制器
    [self presentViewController:alertController animated:YES completion:nil];
}
```

运行app，操作表展示如下：

![ActionSheet](images/AlertControllerActionSheetiPhone.png)

如果`Action Sheet`中有取消按钮，取消按钮每次都会在底部显示，其他按钮会按照添加的顺序显示。在`Action Sheet`内不能添加文本框。如果你添加了文本框，在运行时会抛出下面的异常提醒：

>*** Terminating app due to uncaught exception 'NSInternalInconsistencyException', reason: 'Text fields can only be added to an alert controller of style UIAlertControllerStyleAlert'

如上面说到的在iPad中，`Action Sheet`以弹出框的形式呈现。弹出框总是需要一个锚点，锚点可以是源视图，也可以是按钮。在这个demo中，我们用按钮触发弹出框，所以这里将把按钮作为锚点。`showSheet: `方法更新后如下：

```
- (IBAction)showSheet:(UIButton *)sender
{
    ...
    UIPopoverPresentationController *popover = alertController.popoverPresentationController;
    if (popover)
    {
        popover.sourceView = sender;
        popover.sourceRect = sender.bounds;
        popover.permittedArrowDirections = UIPopoverArrowDirectionAny;
    }
    
    // 3.显示警报控制器
    [self presentViewController:alertController animated:YES completion:nil];
}
```

在iPhone中，上面方法会返回`nil`。如果在iPad中没有添加上面方法，运行时会出现下面崩溃提示：

> *** Terminating app due to uncaught exception 'NSGenericException', reason: 'Your application has presented a UIAlertController (<UIAlertController: 0x7f88c85221f0>) of style UIAlertControllerStyleActionSheet. The modalPresentationStyle of a UIAlertController with this style is UIModalPresentationPopover. You must provide location information for this popover through the alert controller's popoverPresentationController. You must provide either a sourceView and sourceRect or a barButtonItem.  If this information is not known when you present the alert controller, you may provide it in the UIPopoverPresentationControllerDelegate method -prepareForPopoverPresentation.'

现在，`Action Sheet`以触发它的按钮为锚点，以弹出框形式展现。

![ActionSheetiPad](images/AlertControllerActionSheetiPad.png)

> 当`Action Sheet`以弹出框形式展现时，`UIAlertController`会自动取消**Cancel**按钮，用户可以通过点击弹出框以外的区域来取消弹出框。

#### 隐藏警报控制器

警报控制器会在用户点击按钮后自动消失，如果需要，也可以在代码中实现自动隐藏。一般在app进入后台时隐藏警告框和选择表。进入`viewDidLoad`方法，在[通知中心](https://github.com/pro648/tips/wiki/%E5%A7%94%E6%89%98%E3%80%81%E9%80%9A%E7%9F%A5%E4%BC%A0%E5%80%BC%E7%9A%84%E7%94%A8%E6%B3%95%E4%B8%8E%E5%8C%BA%E5%88%AB)注册观察者，接收app进入后台的通知，在接收到通知的块中隐藏警报控制器。最后一定记得移除观察者，否则释放当前控制器时app会崩溃。

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    
    // app 进入后台后隐藏警报控制器
    [[NSNotificationCenter defaultCenter] addObserverForName:UIApplicationDidEnterBackgroundNotification object:nil queue:nil usingBlock:^(NSNotification * _Nonnull note) {
        [self.presentedViewController dismissViewControllerAnimated:YES completion:nil];
    }];
}

- (void)dealloc
{
    // 移除观察者
    [[NSNotificationCenter defaultCenter] removeObserver:self name:UIApplicationDidEnterBackgroundNotification object:nil];
}
```

#### 总结

下面总结下`Alert View`和`Action Sheet`的异同。

警告框`Alert View`

- 以modal方式展示，在视图控制器中心显示，点击警告框以外区域不能隐藏警告控制器。
- 可以添加任意数量文本框。
- 按钮在一个和两个时横向排布，此时，**Cancel**按钮若存在，则处于左侧；大于两个时竖列排布，此时，**Cancel**按钮若存在，则处于底部。其他按钮按照添加顺序排布。

操作表`Action Sheet`

- 以popover方式展示，在视图控制器底部或以源视图为锚点显示，点击选择表以外的区域可以隐藏警告控制器。
- 不能添加文本框。
- 按钮竖列排布，在iPhone中，**Cancel**按钮默认在底部显示；在iPad中，**Cancel**按钮默认不现实。

`Alert View`和`Action Sheet`都只能包含一个`UIAlertActionStyleCancel`样式的按钮，否则运行时会崩溃。`UIAlertController`类只能原样使用，不支持子类化。此类的视图层次结构是私有的，不能修改。

---

Demo名称：AlertController   
源码地址：<https://github.com/pro648/BasicDemos-iOS>

参考资料：

1. [UIAlertController Changes in iOS 8](https://useyourloaf.com/blog/uialertcontroller-changes-in-ios-8/)
2. [UIAlertController](https://developer.apple.com/reference/uikit/uialertcontroller?changes=latest_major&language=objc#overview)

欢迎更多指正：<https://github.com/pro648/tips/wiki>