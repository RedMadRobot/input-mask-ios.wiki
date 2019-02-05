Given you have already [installed](https://github.com/RedMadRobot/input-mask-ios/blob/master/README.md#installation) our library, let's get started and put together a small project.

## Simple UITextField for phone numbers

Drop an object on your scene and cofigure it as a `MaskedTextFieldDelegate`:

![Interface Builder](https://raw.githubusercontent.com/RedMadRobot/input-mask-ios/assets/Assets/ib-step00.png "Interface Builder")

Assign your `UITextField.delegate` to be this object: 

![Interface Builder](https://raw.githubusercontent.com/RedMadRobot/input-mask-ios/assets/Assets/ib-step01.png "Interface Builder")

Make sure your `ViewController` knows its residents:

![Interface Builder](https://raw.githubusercontent.com/RedMadRobot/input-mask-ios/assets/Assets/ib-step02.png "Interface Builder")

```swift
open class ViewController: UIViewController {
    @IBOutlet weak var listener: MaskedTextFieldDelegate!
    @IBOutlet weak var field: UITextField! 
}
```

Check that your object's `Primary Mask Format` contains a proper mask pattern:

```
+7 ([000]) [000] [00] [00]
```

Prepare for receiving text changed events by assigning your `ViewController` as a `delegate` to `MaskedTextFieldDelegate` object:

![Interface Builder](https://raw.githubusercontent.com/RedMadRobot/input-mask-ios/assets/Assets/ib-step03.png "Interface Builder")

Make your `ViewController` to implement `MaskedTextFieldDelegateListener`:

```swift
open class ViewController: UIViewController, MaskedTextFieldDelegateListener {    
    @IBOutlet weak var listener: MaskedTextFieldDelegate!
    @IBOutlet weak var field: UITextField!
    
    open func textField(
        _ textField: UITextField,
        didFillMandatoryCharacters complete: Bool,
        didExtractValue value: String
    ) {
        print(value)
    }
}
```

All set. Run.

Sample project is located under under [`Source/Sample`](https://github.com/RedMadRobot/input-mask-ios/tree/master/Source/Sample).