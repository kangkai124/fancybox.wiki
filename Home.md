# fancyBox3 中文文档

> 说明：本文档仅供参考，更新不及时请查看[官方文档](https://fancyapps.com/fancybox/3/docs/)。

## 1. 介绍

fancyBox是一个JavaScript库，它以优雅的方式展示图片，视频和一些html内容。它包含你所期望的一切特性—支持手势，响应式和高度自定义。

### 1.1 依赖

推荐jQuery 3+，但是fancyBox仍支持jQery 1.9.1+和jQuery 2+。

> 注意
>
> 如果你在图片缩放时遇到了问题，请升级jQuery到最近版本（至少v3.2.1）。



### 1.2 兼容

fancyBox支持触摸操作，而且支持缩放等手势操作。对移动端和PC端都十分合适。

fancyBox已经在在下列浏览器测试：

- Chrome
- firefox
- IE10/11
- Edge
- IOS Safari
- Nexus 7 Chrome




## 2. 配置

可以通过引入`.css`和`.js`到html文档中来使用fancyBox。确保在这之前引入了jQuery库。下面是使用fancyBox的一个基本的HTML模板：

```js
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>My page</title>

	<!-- CSS -->
	<link rel="stylesheet" type="text/css" href="jquery.fancybox.min.css">
</head>
<body>

	<!-- Your HTML content goes here -->

	<!-- JS -->
	<script src="//code.jquery.com/jquery-3.2.1.min.js"></script>
	<script src="jquery.fancybox.min.js"></script>
</body>
</html>
```

> 注意
>
> - 先引入jQuery
> - 如果页面中已经引入过jQuery，不能再次引入
> - 不要同时引入`fancybox.js`和`fancybox.min.js`
> - 一些方法（ajax，iframes，等）必须在一个web服务器上才可以正常运行，在浏览器打开一个本地文件是无法正常工作的



### 2.1 下载fancyBox

可以在[GIthub](https://github.com/fancyapps/fancybox)下载最新的版本。

或者直接引用cdnjs—[https://cdnjs.com/libraries/fancybox](https://cdnjs.com/libraries/fancybox)。



### 2.2 包管理工具

fancyBox还可以通多Bower和npm安装。

```js
# NPM
npm install @fancyapps/fancybox --save

# Bower
bower install fancybox --save
```



## 3. 使用



### 3.1 使用data属性初始化

最基本的用法是通过添加`data-fancybox`属性到一个超链接标签。标题可以通过`data-capiton`添加。例如：

```html
<a href="image.jpg" data-fancybox data-caption="My caption">
	<img src="thumbnail.jpg" alt="" />
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/rYLzBR?editors=1000)

这种方式使用默认的选项，可以查看[选项](http://fancyapps.com/fancybox/3/docs/#options)进行自定义配置，或者使用`data-options`属性。



### 3.2 使用JavaScript初始化

使用jQuery选择器选择一个元素，然后调用`fancybox`方法：

```js
<script type="text/javascript">
	$("[data-fancybox]").fancybox({
		// Options will go here
	});
</script>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/JOKyYo?editors=1010)

使用这种方式，只有被选中的元素才可以触发点击事件。

为了可以现在或之后存在的元素都可以触发点击事件，使用`selector`选项。例如：

```js
$().fancybox({
  selector : '[data-fancybox="images"]',
  loop     : true
});
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/zPBEdz?editors=1010)



### 3.3 手动调用fancyBox

fancyBox允许使用JavaScript随时触发，因此不必需要通过某一个元素触发。下面例子为展示一段简单点信息：

```js
$.fancybox.open('<div class="message"><h2>Hello!</h2><p>You are awesome!</p></div>');
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/xPOLVb?editors=1010)

通过[API](http://fancyapps.com/fancybox/3/docs/#api)查看更多的信息和例子。



### 3.4 分组

如果你有一组元素，组内元素使用相同的`data-fancybox`值就可以组成一个相册。不同的组应该使用不同的属性值加以区分。

```html
<a href="image_1.jpg" data-fancybox="group" data-caption="Caption #1">
	<img src="thumbnail_1.jpg" alt="" />
</a>

<a href="image_2.jpg" data-fancybox="group" data-caption="Caption #2">
	<img src="thumbnail_2.jpg" alt="" />
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/qVNXrZ?editors=1000)

> 注意
>
> fancyBox根据给定的url自己尝试检测内容的类型。如果无法检测，该类型可以使用`data-type`属性手动添加。

```html
<a href="images.php?id=123" data-type="image" data-caption="Caption">
	Show image
</a>
```



## 4. 媒体类型



### 4.1 图片

建议使用fancyBox的方法是用小尺寸的图片链接到大尺寸图片：

```html
<a href="image.jpg" data-fancybox="images" data-caption="My caption">
	<img src="thumbnail.jpg" alt="" />
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/mqEMGX?editors=1000)

默认情况下，fancyBox会在一张图片展示前进行预加载。你可以选择立即显示图片，这样当加载完成后会渲染和显示完整尺寸的图片。不过，以下属性是必须添加的：

- `data-width` - 图片的完整宽度
- `data-height` - 图片的完整高度

```html
<a href="image.jpg" data-fancybox="images" data-width="2048" data-height="1365">
    <img src="thumbnail.jpg" />
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/JOKywE?editors=1000)

fancyBox支持`scrset`，它的作用是根据不同的可视区域显示不同尺寸的图片。你可以使用这个属性来减少移动端用户的下载时间。例如：

```html
<a href="medium.jpg" data-fancybox="images" data-srcset="large.jpg 1600w, medium.jpg 1200w, small.jpg 640w">
	<img src="thumbnail.jpg" />
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/gXMxJj?editors=1000)

fancyBox还支持禁止右键下载来保护图片。当然这无法阻止那些下定决心下载的用户，但是可以让大多数想要盗取你文件的用户失望。

```js
$('[data-fancybox]').fancybox({
  protect: true
})
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/rYLGBe)



### 4.2 行内HTML

对于行内元素，创建一个隐藏的元素并独特的`is`属性：

```html
<div style="display: none;" id="hidden-content">
	<h2>Hello</h2>
	<p>You are awesome.</p>
</div>
```

然后只需要创建一个带有`data-src`属性的超链接，该属性值匹配之前隐藏元素的id（优先使用# ）：

```html
<a data-fancybox data-src="#hidden-content" href="javascript:;">
	Trigger the fancyBox
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/OOXxLa)

这段代码会产生一个关闭按钮（如果你没有通过`smallBtn: false`禁用的话），这个按钮只设置了居中。因此你可以很轻松地通过css来进行样式自定义。



### 4.3 Ajax

想要通过Ajax加载内容，需要在超链接添加`data-type="ajax"`属性：

```html
<a data-fancybox data-type="ajax" data-src="my_page.com/path/to/ajax/" href="javascript:;">
	AJAX content
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/qVNPEX?editors=1100)

另外，可以使用`data-filter`属性定义一个选择器，来显示响应的一部分。这个选择器需要是一个合法的jQuery选择器：

```html
<a data-fancybox data-type="ajax" data-src="my_page.com/path/to/ajax/" data-filter="#two" href="javascript:;">
	AJAX content
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/QOEqwe?editors=1100)



### 4.4 Iframe

如果内容可以展示在页面，并且放在iframe中不会被脚本或者安全策略禁止，它就可以在fancyBox中展示：

```html
<a data-fancybox data-type="iframe" data-src="http://codepen.io/fancyapps/full/jyEGGG/" href="javascript:;">
	Webpage
</a>

<a data-fancybox data-type="iframe" data-src="https://mozilla.github.io/pdf.js/web/viewer.html" href="javascript:;">
	Sample PDF
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/dZXVoJ?editors=1000)

To access and control fancyBox in parent window from inside an iframe:

```js
// 根据内容调整iframe的高度
parent.jQuery.fancybox.getInstance().update();

// 关闭当前的fancyBox实例
parent.jQuery.fancybox.getInstance().close();
```

Iframe尺寸可以通多CSS调整：

```css
.fancybox-slide--iframe .fancybox-content {
	width  : 800px;
	height : 600px;
	max-width  : 80%;
	max-height : 80%;
	margin: 0;
}
```

CSS样式可以被JS覆盖，如果需要的话：

```js
$("[data-fancybox]").fancybox({
	iframe : {
		css : {
			width : '600px'
		}
	}
});
```

如果你没有禁止iframe的预加载（使用`preload`），那么fancyBox会尝试计算内容的尺寸，并且会根据内容的调整iframe的宽高。注意，这依赖于[同源策略](https://en.wikipedia.org/wiki/Same-origin_policy)，因此会有一些限制。

下面这个例子禁止了iframe的预加载，并且用取消按钮代替了工具栏。

```js
$('[data-fancybox]').fancybox({
	toolbar  : false,
	smallBtn : true,
	iframe : {
		preload : false
	}
})
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/rYLGeM?editors=1010)



## 5. 嵌入

支持的网站可以展示在fancyBox中，只需要提供页面的地址即可：

```html
<a data-fancybox href="https://www.youtube.com/watch?v=_sI_Ps7JSEk">
  YouTube video
</a>

<a data-fancybox href="https://vimeo.com/191947042">
  Vimeo video
</a>

<a data-fancybox href="https://www.google.com/maps/search/Empire+State+Building/">
	Google Map
</a>

<a data-fancybox href="https://www.instagram.com/p/BNXYW8-goPI/?taken-by=jamesrelfdyer" data-caption="<span title=&quot;Edited&quot;>balloon rides at dawn ✨🎈<br>was such a magical experience floating over napa valley as the golden light hit the hills.<br><a href=&quot;https://www.instagram.com/jamesrelfdyer/&quot;>@jamesrelfdyer</a></span>">
	Instagram photo
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/zPBEBN?editors=1000)



### 5.1 视频尺寸

通过CSS调整视频的显示大小：

```js
.fancybox-slide--video .fancybox-content {
	width  : 800px;
	height : 600px;
	max-width  : 80%;
	max-height : 80%;
}
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/YEWrWL?editors=1100)

显然，你可以选择你喜欢的尺寸。部分未支持的画面比例，可以[参照这个方法](https://codepen.io/fancyapps/pen/NgKNRz?editors=1010)。



### 5.2 视频参数

通过url中的参数控制视频

```html
<a data-fancybox href="https://www.youtube.com/watch?v=_sI_Ps7JSEk&amp;autoplay=1&amp;rel=0&amp;controls=0&amp;showinfo=0">
  YouTube video - hide controls and info
</a>

<a data-fancybox href="https://vimeo.com/191947042?color=f00">
  Vimeo video - custom color
</a>
```

[在CodePen上查看例子](http://codepen.io/fancyapps/pen/ooLGzE?editors=1000)

通过JavaScript控制视频：

```js
$('[data-fancybox]').fancybox({
	youtube : {
		controls : 0,
		showinfo : 0
	},
	vimeo : {
		color : 'f00'
	}
});
```

[在CodePen上查看例子](http://codepen.io/fancyapps/pen/xPOXRL?editors=1010)



## 6. 选项

默认选项值快速参考：

```js
var defaults = {

    // 相册循环浏览
    loop : false,

    // 图片周围的margin，如果视口（viewport）宽度小于800px则忽略
    margin : [44, 0],

    // Horizontal space between slides
    gutter : 50,

    // 键盘浏览
    keyboard : true,

    // 是否在屏幕边缘显示箭头
    arrows : true,

    // 是否显示infobar (顶部的counter and arrows)
    infobar : true,

    // 是否显示顶部的toolbar
    toolbar : true,

    // 控制顶部toolbar里显示的图表
    // Buttons will be created using templates from `btnTpl` option
    // and they will be placed into toolbar (class="fancybox-toolbar"` element)
    buttons : [
        'slideShow',
        'fullScreen',
        'thumbs',
        'share',
        //'download',
        //'zoom',
        'close'
    ],

    // 探测"idle"的时间(秒)
    idleTime : 3,

    // 是否在右上角显示关闭按钮
  	// 如果设置为'auto',遇到内容类型为html,inline,ajax时显示
    // Use template from `btnTpl.smallBtn` for customization
    smallBtn : 'auto',

    // 保护文件，禁止右键下载
    protect : false,

    // Shortcut to make content "modal" - 禁止键盘浏览，隐藏按钮等
    modal : false,

    image : {
      	// 预加载
      	// 需要预定义图片的尺寸
      	// 设置为'auto'，自动在预览图中缩放
        preload : "auto"

    },

    ajax : {

        // 请求ajax的配置
        settings : {

            // This helps to indicate that request comes from the modal
            // Feel free to change naming
            data : {
                fancybox : true
            }
        }

    },

    iframe : {

        // Iframe template
        tpl : '<iframe id="fancybox-frame{rnd}" name="fancybox-frame{rnd}" class="fancybox-iframe" frameborder="0" vspace="0" hspace="0" webkitAllowFullScreen mozallowfullscreen allowFullScreen allowtransparency="true" src=""></iframe>',

        // Preload iframe before displaying it
        // This allows to calculate iframe content width and height
        // (note: Due to "Same Origin Policy", you can't get cross domain data).
        preload : true,

        // Custom CSS styling for iframe wrapping element
        // You can use this to set custom iframe dimensions
        css : {},

        // Iframe tag attributes
        attr : {
            scrolling : 'auto'
        }

    },

    // Default content type if cannot be detected automatically
    defaultType : 'image',

    // Open/close animation type
    // Possible values:
    //   false            - disable
    //   "zoom"           - zoom images from/to thumbnail
    //   "fade"
    //   "zoom-in-out"
    //
    animationEffect : "zoom",

    // Duration in ms for open/close animation
    animationDuration : 500,

    // Should image change opacity while zooming
    // If opacity is "auto", then opacity will be changed if image and thumbnail have different aspect ratios
    zoomOpacity : "auto",

    // Transition effect between slides
    //
    // Possible values:
    //   false            - disable
    //   "fade'
    //   "slide'
    //   "circular'
    //   "tube'
    //   "zoom-in-out'
    //   "rotate'
    //
    transitionEffect : "fade",

    // Duration in ms for transition animation
    transitionDuration : 366,

    // Custom CSS class for slide element
    slideClass : '',

    // Custom CSS class for layout
    baseClass : '',

    // Base template for layout
    baseTpl	:
        '<div class="fancybox-container" role="dialog" tabindex="-1">' +
            '<div class="fancybox-bg"></div>' +
            '<div class="fancybox-inner">' +
                '<div class="fancybox-infobar">' +
                    '<span data-fancybox-index></span>&nbsp;/&nbsp;<span data-fancybox-count></span>' +
                '</div>' +
                '<div class="fancybox-toolbar">{{buttons}}</div>' +
                '<div class="fancybox-navigation">{{arrows}}</div>' +
                '<div class="fancybox-stage"></div>' +
                '<div class="fancybox-caption-wrap"><div class="fancybox-caption"></div></div>' +
            '</div>' +
        '</div>',

    // Loading indicator template
    spinnerTpl : '<div class="fancybox-loading"></div>',

    // Error message template
    errorTpl : '<div class="fancybox-error"><p>{{ERROR}}<p></div>',

    btnTpl : {

        download : '<a download data-fancybox-download class="fancybox-button fancybox-button--download" title="{{DOWNLOAD}}">' +
                    '<svg viewBox="0 0 40 40">' +
                        '<path d="M20,23 L20,8 L20,23 L13,16 L20,23 L27,16 L20,23 M26,28 L13,28 L27,28 L14,28" />' +
                    '</svg>' +
                '</a>',

        zoom : '<button data-fancybox-zoom class="fancybox-button fancybox-button--zoom" title="{{ZOOM}}">' +
                    '<svg viewBox="0 0 40 40">' +
                        '<path d="M 18,17 m-8,0 a 8,8 0 1,0 16,0 a 8,8 0 1,0 -16,0 M25,23 L31,29 L25,23" />' +
                    '</svg>' +
                '</button>',

        close : '<button data-fancybox-close class="fancybox-button fancybox-button--close" title="{{CLOSE}}">' +
                    '<svg viewBox="0 0 40 40">' +
                        '<path d="M10,10 L30,30 M30,10 L10,30" />' +
                    '</svg>' +
                '</button>',

        // This small close button will be appended to your html/inline/ajax content by default,
        // if "smallBtn" option is not set to false
        smallBtn   : '<button data-fancybox-close class="fancybox-close-small" title="{{CLOSE}}"></button>',

        // Arrows
        arrowLeft : '<button data-fancybox-prev class="fancybox-button fancybox-button--arrow_left" title="{{PREV}}">' +
                        '<svg viewBox="0 0 40 40">' +
                          '<path d="M10,20 L30,20 L10,20 L18,28 L10,20 L18,12 L10,20"></path>' +
                        '</svg>' +
                      '</button>',

        arrowRight : '<button data-fancybox-next class="fancybox-button fancybox-button--arrow_right" title="{{NEXT}}">' +
                      '<svg viewBox="0 0 40 40">' +
                        '<path d="M30,20 L10,20 L30,20 L22,28 L30,20 L22,12 L30,20"></path>' +
                      '</svg>' +
                    '</button>'
    },

    // Container is injected into this element
    parentEl : 'body',


    // Focus handling
    // ==============

    // Try to focus on the first focusable element after opening
    autoFocus : false,

    // Put focus back to active element after closing
    backFocus : true,

    // Do not let user to focus on element outside modal content
    trapFocus : true,


    // Module specific options
    // =======================

    fullScreen : {
        autoStart : false,
    },

    // Set `touch: false` to disable dragging/swiping
    touch : {
        vertical : true,  // Allow to drag content vertically
        momentum : true   // Continue movement after releasing mouse/touch when panning
    },

    // Hash value when initializing manually,
    // set `false` to disable hash change
    hash : null,

    // Customize or add new media types
    // Example:
    /*
    media : {
        youtube : {
            params : {
                autoplay : 0
            }
        }
    }
    */
    media : {},

    slideShow : {
        autoStart : false,
        speed     : 4000
    },

    thumbs : {
        autoStart   : false,                  // Display thumbnails on opening
        hideOnClose : true,                   // Hide thumbnail grid when closing animation starts
        parentEl    : '.fancybox-container',  // Container is injected into this element
        axis        : 'y'                     // Vertical (y) or horizontal (x) scrolling
    },

    // Use mousewheel to navigate gallery
    // If 'auto' - enabled for images only
    wheel : 'auto',

    // Callbacks
    //==========

    // See Documentation/API/Events for more information
    // Example:
    /*
        afterShow: function( instance, current ) {
             console.info( 'Clicked element:' );
             console.info( current.opts.$orig );
        }
    */

    onInit       : $.noop,  // When instance has been initialized

    beforeLoad   : $.noop,  // Before the content of a slide is being loaded
    afterLoad    : $.noop,  // When the content of a slide is done loading

    beforeShow   : $.noop,  // Before open animation starts
    afterShow    : $.noop,  // When content is done loading and animating

    beforeClose  : $.noop,  // Before the instance attempts to close. Return false to cancel the close.
    afterClose   : $.noop,  // After instance has been closed

    onActivate   : $.noop,  // When instance is brought to front
    onDeactivate : $.noop,  // When other instance has been activated


    // Interaction
    // ===========

    // Use options below to customize taken action when user clicks or double clicks on the fancyBox area,
    // each option can be string or method that returns value.
    //
    // Possible values:
    //   "close"           - close instance
    //   "next"            - move to next gallery item
    //   "nextOrClose"     - move to next gallery item or close if gallery has only one item
    //   "toggleControls"  - show/hide controls
    //   "zoom"            - zoom image (if loaded)
    //   false             - do nothing

    // Clicked on the content
    clickContent : function( current, event ) {
        return current.type === 'image' ? 'zoom' : false;
    },

    // Clicked on the slide
    clickSlide : 'close',

    // Clicked on the background (backdrop) element
    clickOutside : 'close',

    // Same as previous two, but for double click
    dblclickContent : false,
    dblclickSlide   : false,
    dblclickOutside : false,


    // Custom options when mobile device is detected
    // =============================================

    mobile : {
        idleTime : false,
        margin   : 0,

        clickContent : function( current, event ) {
            return current.type === 'image' ? 'toggleControls' : false;
        },
        clickSlide : function( current, event ) {
            return current.type === 'image' ? 'toggleControls' : 'close';
        },
        dblclickContent : function( current, event ) {
            return current.type === 'image' ? 'zoom' : false;
        },
        dblclickSlide : function( current, event ) {
            return current.type === 'image' ? 'zoom' : false;
        }
    },


    // Internationalization
    // ============

    lang : 'en',
    i18n : {
        'en' : {
            CLOSE       : 'Close',
            NEXT        : 'Next',
            PREV        : 'Previous',
            ERROR       : 'The requested content cannot be loaded. <br/> Please try again later.',
            PLAY_START  : 'Start slideshow',
            PLAY_STOP   : 'Pause slideshow',
            FULL_SCREEN : 'Full screen',
            THUMBS      : 'Thumbnails',
            DOWNLOAD    : 'Download',
            SHARE       : 'Share',
            ZOOM        : 'Zoom'
        },
        'de' : {
            CLOSE       : 'Schliessen',
            NEXT        : 'Weiter',
            PREV        : 'Zurück',
            ERROR       : 'Die angeforderten Daten konnten nicht geladen werden. <br/> Bitte versuchen Sie es später nochmal.',
            PLAY_START  : 'Diaschau starten',
            PLAY_STOP   : 'Diaschau beenden',
            FULL_SCREEN : 'Vollbild',
            THUMBS      : 'Vorschaubilder',
            DOWNLOAD    : 'Herunterladen',
            SHARE       : 'Teilen',
            ZOOM        : 'Maßstab'
        }
    }

};
```

通过传入`fancybox`方法一个对象来设置一个实例：

```js
$("[data-fancybox]").fancybox({
	thumbs : {
		autoStart : true
	}
});
```

可以通过`$.fancybox.defaults`命名空间修改fancyBox的默认选项：

```js
$.fancybox.defaults.animationEffect = "fade";
```

对于单独的元素可以通过`data-options`属性进行自定义。这个属性值要求JSON格式的对象：

```html
<a data-fancybox data-options='{"caption" : "My caption", "src" : "https://codepen.io/about/", "type" : "iframe"}' href="javascript:;" class="btn">
	Open external page
</a>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/zPBEww?editors=1000)



## 7. API

API提供了一系列的方法来控制fancyBox。这些方法帮助你扩展插件，整合到其他的web应用中。



### 7.1 核心方法

核心方法影响、控制实例：

```js
// 只关闭当前active状态或者所有的fancyBox实例
$.fancybox.close( true );

// 打开fancyBox
$.fancybox.open( items, opts, index );
```

通过jQuery将相册中的元素变为jQuery对象或者包含纯对象的数组，进行更多操作如创建定义点击事件。

```js
var $links = $('.fancybox');

$links.on('click', function() {

	$.fancybox.open( $links, {
		// 自定义内容
	}, $links.index( this ) );

	return false;
});
```

手动创建一组对象，组内元素应该组训一下规则：

```js
{
  	src  : '' // 资源
	type : '' // 类型: image|inline|ajax|iframe|html (optional)
	opts : {} // 选项 (optional)
}
```

下面是一个通过JavaScript打开相册的例子：

```js
$.fancybox.open([
	{
		src  : '1_b.jpg',
		opts : {
			caption : 'First caption'
		}
	},
	{
		src  : '2_b.jpg',
		opts : {
			caption : 'Second caption'
		}
	}
], {
	loop : false
});
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/WXxZMv?editors=1010)

fancyBox允许只传一个对象。打开行内元素的例子：

```js
$.fancybox.open({
	src  : '#hidden-content',
	type : 'inline',
	opts : {
		afterShow : function( instance, current ) {
			console.info( 'done!' );
		}
	}
});
// 译者注：行内元素如下
<div id="#hidden-content">
  <p>...content</p>
</div>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/mqEqgr?editors=1010)

如果你想展示一些html文档（例如一段信息），你只需要使用很简单的一句语法。fancyBox建议使用一个wrapper包裹你的内容。

```js
$.fancybox.open('<div class="message"><h2>Hello!</h2><p>You are awesome!</p></div>');
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/JOKOgP)



### 7.2 实例的方法

你需要定义一个实例来使用实例的方法。

```js
var instance = $.fancybox.open(
	// 内容和选项
);
```

从当前active的实例中获取信息：

````js
var instance = $.fancybox.getInstance();
````

回调函数的第一个参数返回实例信息：

```js
$("[data-fancybox]").fancybox({
	afterShow : function( instance, current ) {
		console.info( instance );
	}
});
```

实例可以调用以下方法：

```js
// 跳到下一个相册元素
instance.next( duration );

//跳到上一个相册元素
instance.previous( duration );

// 调到选中的相册元素
instance.jumpTo( index, duration );

// 检测当前尺寸是否小于实际尺寸
instance.isScaledDown();

// 缩放到实际尺寸
instance.scaleToActual( x, y, duration );

// 检测尺寸是否超过父元素
instance.canPan();

// 缩放适应父元素尺寸
instance.scaleToFit( duration );

// 更新滑块的内容和位置
instance.update();

// Update slide position and scale content to fit
instance.updateSlide( slide );

// Update infobar values, navigation button states and reveal caption
instance.updateControls( force );

// Load custom content into the slide
instance.setContent( slide, content );

// Show loading icon inside the slide
instance.showLoading( slide );

// Remove loading icon from the slide
instance.hideLoading( slide );

// Try to find and focus on the first focusable element
instance.focus();

// Activates current instance, brings it to the front
instance.activate();

// Close instance
instance.close();
```

你可以这样使用：

```js
$.fancybox.getInstance().jumpTo(1);
```

或者：

```js
$.fancybox.getInstance('jumpTo', 1);
```



### 7.3 事件

fancyBox支持触发以下事件：

```js
beforeLoad   : 滑块的内容加载前
afterLoad    : 滑块内容加载后

beforeShow   : 打开动画开始前
afterShow    : 内容或者动画加载完成

beforeClose  : 实例准备关闭前，染回`false`取消关闭
afterClose   : 实例关闭后

onInit       : 实例初始化完成
onActivate   : 实例active状态
onDeactivate : 其他实例变为active状态
```

事件可以作为一个对象的函数属性，该对象作为参数传入到fancyBox初始化方法中：

```js
<script type="text/javascript">
	$("[data-fancybox]").fancybox({
		afterShow: function( instance, slide ) {

			// Tip: Each event passes useful information within the event object:

			// Object containing references to interface elements
			// (background, buttons, caption, etc)
			// console.info( instance.$refs );

			// Current slide options
			// console.info( slide.opts );

			// Clicked element
			// console.info( slide.opts.$orig );

			// Reference to DOM element of the slide
			// console.info( slide.$slide );

		}
	});
</script>
```

每一个回调函数接收两个参数—当前的fancyBox实例和当前的相册对象（如果它们存在）。

fancyBox也支持触发所有的实例事件。为了防止和其他的脚本产生干扰，这些事件命名为`.fb`结尾。这些事件函数接收3个参数—事件（event），当前的fancyBox实例和当前的相册对象。

下面例子是绑定`afterShow`事件：

```js
$(document).on('afterShow.fb', function( e, instance, slide ) {
	// Your code goes here
});
```

如果你想阻止当前弹窗的关闭（例如在表单提交之后），可以使用`beforeClose`。只需要返回`false`即可：

```js
beforeClose : function( instance, current, e ) {
	if ( $('#my-field').val() == '' ) {
		return false;
	}
}
```

## 8. 模块

fancyBox代码被分成几个扩展核心功能的文件（模块）。你可以通过去除不必要的模块来构建你自己的fancyBox版本。如果需要，每一个模块有自己的`.js`和`.css`文件。

```js
// 自定义、添加新的媒体类型
// 例如:
/*
media : {
	youtube : {
		params : {
			autoplay : 0
		}
	}
}
*/
media : {},

slideShow : {
	autoStart : false,
	speed     : 4000
},

thumbs : {
	autoStart   : false,                  // 打开时显示缩略图
	hideOnClose : true,                   // Hide thumbnail grid when closing animation starts
	parentEl    : '.fancybox-container',  // Container is injected into this element
	axis        : 'y'                     // Vertical (y) or horizontal (x) scrolling
}

Example (show thumbnails on start):


```

开始时展示缩略图的例子：

```js
$('[data-fancybox="images"]').fancybox({
	thumbs : {
		autoStart : true
	}
})
```

If you would inspect fancyBox instance object, you would find that same keys ar captialized - these are references for each module object. Also, you would notice that fancyBox uses common naming convention to prefix jQuery objects with `$`.

下面例子为如何拿到缩略图栅格元素：

```js
$.fancybox.getInstance().Thumbs.$grid
```

下面例子为如何调用切换缩略图的方法：

```js
$.fancybox.getInstance().Thumbs.toggle();
```

可使用的方法列表：

```js
Thumbs.focus()
Thumbs.update();
Thumbs.hide();
Thumbs.show();
Thumbs.toggle();

FullScreen.request( elem );
FullScreen.exit();
FullScreen.toggle( elem );
FullScreen.isFullscreen();
FullScreen.enabled();

SlideShow.start();
SlideShow.stop();
SlideShow.toggle();
```

如果你想禁止哈希模块，使用下面代码片段（引用JS之后）：

```js
$.fancybox.defaults.hash = false;
```



## 9. FAQ

### 1. 打开、关闭导致固定定位的元素移动

在固定定位的元素的class中加入`compensate-for-scrollbar`。例子为使用Bootstrap的navbar组件：

```html
<nav class="navbar navbar-inverse navbar-fixed-top compensate-for-scrollbar">
	<div class="container">
		..
	</div>
</nav>
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/xPOpZx?editors=1000)

上个例子中，脚本会测量滚动条的宽度，创建`compensate-for-scrollbar`样式并将宽度值复制到该样式的`margin-right`属性。因此，如果你的元素宽度设置为`width:100%`，你应该同时使用`left`和`right`定位，例如：

```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
}
```



### 2. 如何自定义标题

你可以使用`caption`选项，它接收一个函数，并且被组内的每个元素调用。例子为增加图片下载链接：

```js
$( '[data-fancybox="images"]' ).fancybox({
    caption : function( instance, item ) {
        var caption = $(this).data('caption') || '';

        if ( item.type === 'image' ) {
            caption = (caption.length ? caption + '<br />' : '') + '<a href="' + item.src + '">Download image</a>' ;
        }

        return caption;
    }
});
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/jarYdo?editors=1010)

在标题右边增加当前图片的序号和图片总数：

```js
$( '[data-fancybox="images"]' ).fancybox({
    infobar : false,
    caption : function( instance, item ) {
        var caption = $(this).data('caption') || '';

        return ( caption.length ? caption + '<br />' : '' ) + 'Image <span data-fancybox-index></span> of <span data-fancybox-count></span>';
    }
});
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/EbyQMQ?editors=1010)

在`caption`方法里面，`this`指向被点击的元素。例子为使用不同的标题：

```js
$( '[data-fancybox]' ).fancybox({
	caption : function( instance, item ) {
		return $(this).find('figcaption').html();
	}
});
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/EbyQzE?editors=1010)



### 3. 如何在tool上创建自定义按钮

创建可重复使用的按钮例子：

```js
// 创建按钮模板
$.fancybox.defaults.btnTpl.fb = '<button data-fancybox-fb class="fancybox-button fancybox-button--fb" title="Facebook">' +
    '<svg viewBox="0 0 24 24">' +
        '<path d="M22.676 0H1.324C.594 0 0 .593 0 1.324v21.352C0 23.408.593 24 1.324 24h11.494v-9.294h-3.13v-3.62h3.13V8.41c0-3.1 1.894-4.785 4.66-4.785 1.324 0 2.463.097 2.795.14v3.24h-1.92c-1.5 0-1.793.722-1.793 1.772v2.31h3.584l-.465 3.63h-3.12V24h6.115c.733 0 1.325-.592 1.325-1.324V1.324C24 .594 23.408 0 22.676 0"/>' +
    '</svg>' +
'</button>';

// 使用时间代理使按钮可点击
$('body').on('click', '[data-fancybox-fb]', function() {
  window.open("https://www.facebook.com/sharer/sharer.php?u="+encodeURIComponent(window.location.href)+"&t="+encodeURIComponent(document.title), '','left=0,top=0,width=600,height=300,menubar=no,toolbar=no,resizable=yes,scrollbars=yes');
});

// 自定义按钮
$( '[data-fancybox="images"]' ).fancybox({
  buttons : [
    'fb',
    'close'
  ]
});
```

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/MOEXmJ)

### 4. 如何重置缩略图栅格的位置

这里没有JS选项去改变缩略图栅格的位置，但是fancyBox允许你使用CSS来改变每个块元素的位置或者尺寸（例如：内容区域，标题或者缩略图栅格）。这是你很自由的改变弹框窗口的外观和样式。

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/RjRQzm)



### 5. 如何禁止touch操作

当你想内容可选择或者可点击，有两个选项：

- 设置`touch:false`完全禁止touch操作
- 添加`data-selectable="true"`属性到你的html元素

[在CodePen上查看例子](https://codepen.io/fancyapps/pen/OOXxLa)