数据持久化就是将文件保存到硬盘，以便下次运行时可以读取或永久保存。iOS提供了一下几种持久化方案：

- user defaults （偏好设置）
- property list 即Plist （属性列表）
- archived objects （归档）
- text file
- SQL databases
- Core Data

在这个demo中我们将使用前面四种方法进行数据持久化。

文件名称：数据持久化  
源码地址：<https://github.com/pro648/BasicDemos-iOS>

#### 创建Demo
在Xcode中创建一个Single View Application，创建后在storyboard中添加控件入下图：

![PersistencDemo](images/DataPersistence.png)

segmented control的segments修改为3，其他控件默认属性即可。在ViewController.m接口部分创建如下连接：
 
```
@property (strong, nonatomic) IBOutlet UISegmentedControl *segments;
@property (strong, nonatomic) IBOutlet UIActivityIndicatorView *spinner;
@property (strong, nonatomic) IBOutlet UIButton *spinningButton;
@property (strong, nonatomic) IBOutlet UISwitch *cSwitch;
@property (strong, nonatomic) IBOutlet UITextField *textField;
@property (strong, nonatomic) IBOutlet UIProgressView *progressBar;
@property (strong, nonatomic) IBOutlet UISlider *slider1;
@property (strong, nonatomic) IBOutlet UISlider *slider2;
@property (strong, nonatomic) IBOutlet UISlider *slider3;
@property (strong, nonatomic) IBOutlet UITextView *textBox;
```

#### User Defaults

- 运行时，NSUserDefaults从用户的默认数据库读取程序设定，NSUserDefaults的缓存避免了每次获取数据都要读取数据库。
- NSUserDefaults可以保存floats、doubles、integers、Booleans、URLs、NSData、NSString、NSNumber、NSDate、NSArray和NSDictionary类型的数据。
- NSUserDefaults返回的值是不可变的，尽管保存时值是可变的。例如：设定一个可变字符串为MyStringDefault的值，之后用stringForKey:获取到的字符串将不可变。
- NSUserDefaults是线程安全的。

我们会把segmented control和spinner保存为NSUserDefaults。代码如下：

```
// spinner部分
- (IBAction)toggleSpinner:(id)sender
{
    if (_spinner.isAnimating)
    {
        [_spinner stopAnimating];
        [_spinningButton setTitle:@"Start Animating" forState:UIControlStateNormal];
    }
    else
    {
        [_spinner startAnimating];
        [_spinningButton setTitle:@"Stop Animating" forState:UIControlStateNormal];
    }
    
    [[NSUserDefaults standardUserDefaults] setBool:[_spinner isAnimating] forKey:@"SpinnerAnimatingState"];
}

// segmented control部分
if (sender == _segments)
    {
        NSInteger selectedSegment = ((UISegmentedControl *)sender).selectedSegmentIndex;
        [[NSUserDefaults standardUserDefaults] setInteger:selectedSegment forKey:@"SelectedSegmentIndex"];
    }
```
#### Plist
- Plist是一个标准的保存文本和设置的方式，Plist的数据可以是XML格式或二进制格式，也可以在这两种格式间转换，
- Plist支持数据类型有NSData、NSDate、NSNumber、NSString、NSArray和NSDictionary，writeToFile:atomically: 方法会自动检测数据类型，如果不是这些类型，会返回false；反之，返回true。

我们会创建一个key-value词典用以保存内容到Plist。为了能够写入数据，我们创建一个名为controlState的可变词典并添加到控制器。代码如下：

```
// 在ViewController.m中的接口部分添加
@property (strong, nonatomic) NSMutableDictionary *controlState;

// controlValueChanged
else if (sender == _cSwitch)
    {
        [_controlState setValue:[NSNumber numberWithBool:_cSwitch.isOn] forKey:@"SwitchEnabledState"];
    }
    else if (sender == _textField)
    {
        [_controlState setValue:_textField.text forKey:@"TextFieldContents"];

// 保存数据
    NSArray *path = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, true);
    NSString *documentDirectoryPath = [path firstObject];
    NSString *filePath = [documentDirectoryPath stringByAppendingPathComponent:@"componentState.plist"];
    [_controlState writeToFile:filePath atomically:true];
```
1,先获取文档目录，再通过在其末尾添加文件名称的字符串来创建文件路径。其中[path firstObject]也可以写为[path objectAtIndex:0]，区别是：数组为空时使用firstObject返回nil，数组为空时使用objectAtIndex:0程序会崩溃。2，通过writeToFile:atomically:方法自动保存文件。

#### Archived Objects
- 保存的数据是二进制格式。
- 继承时，需要调用 [super encodeWithCoder:encoder]和[super initWithCoder:decoder]方法。
- 必须遵守NSCoding协议，实现下面两个方法。


 ```
 - (void)encodeWithCoder:(NSCoder *)encoder		//归档
  {
    [encoder encodeObject:obj1 forKey:@"obj1Key"];
    [encoder encodeInt:anInt forKey:@"IntValueKey"];
    [encoder encodeFloat:aFloat forKey:@"FloatValueKey"];
  }
-(instancetype)initWithCoder:(NSCoder *)decoder	// 解档
{
    if (!(self = [super init]))
        return nil;
    obj1 = [decoder decodeObjectForKey:@"obj1Key"];
    anInt = [decoder decodeObjectForKey:@"IntValueKey"];
    aFloat = [decoder decodeObjectForKey:@"FloatValueKey"];
}
```

在我们这个demo里，没有自定义数据类型，不需要实现上面两个方法。下面创建一个NSMutableDictionary类型的sliderValues，用来存储slider的值。

``` 
// 在ViewController.m中的接口部分添加
@property (strong, nonatomic) NSMutableDictionary *sliderValue;

// controlValueChanged
    else if (sender == _slider1)
    {
        [_sliderValue setValue:[NSNumber numberWithFloat:_slider1.value] forKey:@"Slider1Key"];
        
        // Update progress bar with slider
        [_progressBar setProgress:_slider1.value];
        [_controlState setValue:[NSNumber numberWithFloat:_progressBar.progress] forKey:@"ProgressBarProgress"];
    }
    else if (sender == _slider2)
        [_sliderValue setValue:[NSNumber numberWithFloat:_slider2.value] forKey:@"Slider2Key"];
    else if (sender == _slider3)
        [_sliderValue setValue:[NSNumber numberWithFloat:_slider3.value] forKey:@"Slider3Key"];
    else
        return ;

// 保存数据
    NSArray *path = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, true);
    NSString *documentDirectoryPath = [path firstObject];
    NSMutableData *data = [NSMutableData data];
    NSKeyedArchiver *archiver = [[NSKeyedArchiver alloc] initForWritingWithMutableData:data];
    [archiver encodeObject:_sliderValue forKey:@"SliderValues"];
    [archiver finishEncoding];
    NSString *dataPath = [documentDirectoryPath stringByAppendingPathComponent:@"ArchivedObjects"];
    [data writeToFile:dataPath atomically:true];
```
同时也需要在 viewDidLoad中进行数组初始化、添加代理、设置textView背景色、textField占位符。

```
- (void)viewDidLoad {
    [super viewDidLoad];
    
    // Do any additional setup after loading the view, typically from a nib.
    _textField.delegate = self;
    _textBox.delegate = self;
    
    _textBox.backgroundColor = [UIColor lightGrayColor];
    _textField.placeholder = @"Text Field";
    
    _controlState = [NSMutableDictionary dictionary];
    _sliderValue = [NSMutableDictionary dictionary];
}
```

#### Text File
把字符串保存为文本文件很简单。人们可以读取文本文件，并且文本文件是夸平台数据类型，保存文本文件需要实现UITextViewDelegate方法。

```
-(void)textViewDidChange:(UITextView *)textView
{
    NSString *textViewContents = textView.text;
    NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, true);
    NSString *documentDirectoryPath = [paths objectAtIndex:0];
    NSString *filePath = [documentDirectoryPath stringByAppendingPathComponent:@"TextViewContents.txt"];
    
    [textViewContents writeToFile:filePath atomically:true encoding:NSUTF8StringEncoding error:nil];
}
```

#### 恢复数据
下次运行时我们在 viewWillAppear内恢复数据。

```
-(void)viewWillAppear:(BOOL)animated
{
    [super viewWillAppear:true];
    
    // Load segmented control selection.
    NSInteger selectedSegmentIndex = [[NSUserDefaults standardUserDefaults] integerForKey:@"SelectedSegmentIndex"];
    _segments.selectedSegmentIndex = selectedSegmentIndex;
    
    if ([[NSUserDefaults standardUserDefaults] boolForKey:@"SpinnerAnimatingState"] == true)
    {
        [_spinner startAnimating];
        [_spinningButton setTitle:@"Stop Animating" forState:UIControlStateNormal];
    }
    else
    {
        [_spinner stopAnimating];
        [_spinningButton setTitle:@"Start Animating" forState:UIControlStateNormal];
    }
    
    NSArray *pathes = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, true);
    NSString *documentsDirectoryPath = [pathes objectAtIndex:0];
    
    // Load data from plist
    if ([[_controlState allKeys] count] == 0)
    {
        NSString *filePath = [documentsDirectoryPath stringByAppendingPathComponent:@"componentState.plist"];
        _controlState = [NSMutableDictionary dictionaryWithContentsOfFile:filePath];
        
        [_cSwitch setOn:[[_controlState objectForKey:@"SwitchEnabledState"] boolValue]];
        _progressBar.progress = [[_controlState objectForKey:@"ProgressBarProgress"] floatValue];
        _textField.text = [_controlState objectForKey:@"TextFieldContents"];
    }
    
    // Decode objects
    if ([[_sliderValue allKeys] count] == 0)
    {
        NSMutableData *data = [[NSMutableData alloc] initWithContentsOfFile:[documentsDirectoryPath stringByAppendingPathComponent:@"ArchivedObjects"]];
        NSKeyedUnarchiver *decoder = [[NSKeyedUnarchiver alloc] initForReadingWithData:data];
        _sliderValue = [decoder decodeObjectForKey:@"SliderValues"];
        
        _slider1.value = [[_sliderValue objectForKey:@"Slider1Key"] floatValue];
        _slider2.value = [[_sliderValue objectForKey:@"Slider2Key"] floatValue];
        _slider3.value = [[_sliderValue objectForKey:@"Slider3Key"] floatValue];
    }
    
    // Read text file
    NSString *filePath = [documentsDirectoryPath stringByAppendingPathComponent:@"TextViewContents.txt"];
    NSString *textViewContents = [NSString stringWithContentsOfFile:filePath encoding:NSUTF8StringEncoding error:nil];
    
    _textBox.text = textViewContents;
}
```
1，从NSUserDefaults读取数据，用以恢复segment的选中状态、Activity Indecator View旋转状态。2，获取documents path,使用NSDictionary方法从plist中读取数据。3，使用与上面相同方法读取数据，使用NSKeyedUnarchiver解档数据到词典。4，使用NSString方法从textfile中读取数据。

---
文件名称：数据持久化  
源码地址：<https://github.com/pro648/BasicDemos-iOS>

欢迎更多指正：<https://github.com/pro648/tips/wiki>
