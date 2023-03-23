# Welcome to the sc-url wiki!
This is a shortcut url extension which is for easier redirect to target page of Chrome. You can setup shortcut word for target url, and easy to use. 

## Directory
- [Usage](#usage)
- [How to go to the setting page](#how-to-go-to-the-setting-page)
- [How does the extension work](#how-to-go-to-the-setting-page)
- [How to use this extension](#how-to-use-this-extension)
- [How to set parameter for target url](#how-to-set-parameter-for-target-url)

## Usage
### How to go to the setting page
You can go to the options page to add your setting, and there are two ways to the options page.

1. Click the extension icon and click 「option」  
![extension icon](https://imgur.com/ZXypvET.png)

2. Go to `chrome://extensions`, and click the detail info of this extension  
![extensions page](https://imgur.com/hJeeyKC.png)
  - And then click the extension option
    ![extension detail](https://imgur.com/Kp3lDNX.png)

3. You will arrive the options page, and you can add your settings for this extension

> Memo: There are two package which are StimulusJS and TailwindCSS in option page. If you are interested in either of them, here are GitHub and Official Website of them
- StimulusJS
    - [GitHub](https://github.com/stimulusjs/stimulus)
    - [Official Website](https://stimulusjs.org/)
- TailwindCSS
    - [GitHub](https://github.com/tailwindlabs/tailwindcss)
    - [Official Website](https://tailwindcss.com/)

### How does the extension work
If you input anything at url of the Chrome and you press enter. The browser will take you to the url which like this:
> https://www.google.com/search?q=%40github+sc-url&rlz=1C5CHFA_enTW898TW898&oq=%40github+sc&aqs=chrome.1.69i57j69i59j0l6.9482j0j7&sourceid=chrome&ie=UTF-8

The part which you typed will become this: `q=%40github+sc-url&`, it will start at `q=` and end with `&`. So I used the regular expression to filter with this part, and get the keyword the extension needed. You can find the regex in this repo if you interested in it! If you have any question or advice for this extension, you can create issue or PR for me.

### How to use this extension
You can try to add the setting like this:
- shortcut： `github`
- target： `https://github.com/`

If you finished the setting, you can input `@github` in browser url and press enter, the extension will listen your input and redirect. The premise is you added the setting, and it just work.

> Important： When you used, the prefix of shortcut is `@`. Don't forget it!

In v2 waiting to be released, generics are supported. You can add several url for same shortcut, but the premise is each the amount of the parameter of url is unique, you can't set the same amount of the parameter more than one.

When you use this extension and you give wrong amount of parameters, it will use the url which is without any parameters if you setted.

### How to set parameter for target url
The parameter is prefix with `$v` and add index, and here provided two example:
> prefix changes
> version <= 2.0: prefix is $
> version > 2.0: prefix is $v


- Settings
    1. no parameter
        - shortcut： `github`
        - target： `https://github.com/VenseChang`
    2. one parameter
        - shortcut： `github`
        - target： `https://github.com/VenseChang/$1`
    3. two parameters
        - shortcut： `github`
        - target： `https://github.com/$1/$2`
- Used
    1. If you input `@github` in url of browser, it will redirect to  
        `https://github.com/VenseChang`  
 
    2. If you input `@github sc-url` in url of browser, it will redirect to  
        `https://github.com/VenseChang/sc-url`  
 
    3. If you input `@github VenseChang sc-url` in url of browser, it will redirect to  
        `https://github.com/VenseChang/sc-url`  
 
    4. If you input `@github Doggy woof` in url of browser, it will redirect to  
        `https://github.com/VenseChang`  
> Memo: The shortcut and parameters split with space

If you have any idea or advice for this extension, you can create issue or PR for me.  

<a href="https://www.buymeacoffee.com/vense" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="41" width="174"></a>