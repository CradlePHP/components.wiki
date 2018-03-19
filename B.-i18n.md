
 - [Install](#install)
 - [Introduction](#intro)
 - [API](#api)
    - [get](#get)
    - [getLanguage](#getLanguage)
    - [save](#save)
    - [translate](#translate)

<a name="intro"></a>
## Introduction

Languages in *Cradle* are fairly robust, simply defined and designed to work with other translating services such as *Google Translate*. The follow figure shows how to set up a french translator.

**Figure 1. French Translator**

```
use Cradle\i18n\Language;
//initial translations
$translations = [
    'Hello' => 'Bonjour',
    'How are you?'  => 'Como tale vous?'
];
 
//load up the translation   
$french = new Language($translations);
 
//you can add translations on the fly
$french->translate('I am good thank you, and you?', 'Bien mercy, et vous?');
 
//now echo some translations
echo $french->get('Hello'); //--> Bonjour
echo $french->get('How are you?'); //--> Como tale vous?
echo $french->get('I am good thank you, and you?'); //--> Bien mercy, et vous?
```

For ease of use we also made the language object accessible as an array. The next figure shows the same as `Figure 1` except that it's using arrays to manipulate the object.

**Figure 2. Languages as Arrays**

```
//initial translations
$translations = [
    'Hello' => 'Bonjour',
    'How are you?'  => 'Como tale vous?'
];
 
//load up the translation   
$french = new Language($translations);
 
//you can add translations on the fly
$french['I am good thank you, and you?] = 'Bien mercy, et vous?';
 
//now echo some translations
echo $french['Hello']; //--> Bonjour
echo $french['How are you?']; //--> Como tale vous?
echo $french['I am good thank you, and you?']; //--> Bien mercy, et vous?
 
foreach($french as $default => $translation) {
    echo $translation;
}
```

Most commonly, websites using languages usually start and end with loading and saving translation files. Using *Cradle's* language object through the life of the page and later saving will keep your languages file always up to date.

> **Note:** Cradle does not do the actual translating on its own. Once the file is generated and saved you should run it through a translating service.

**Figure 3. Loading and Saving a Language File**

```
//load up a translation file
$translations = include '/path/to/french.php';
$french = new Language($translations);
 
//add to translation
$french['I am good thank you, and you?] = 'Bien mercy, et vous?';
 
//save back to file
$french->save('/path/to/french.php');
```

----

<a name="api"></a>
## API

----

<a name="get"></a>

### get

Returns the translated key. if the key is not set it will set the key to the value of the key 

#### Usage

```
$language->get(string );
```

#### Parameters

 - `string `

Returns `string`

#### Example

```
$language->get();
```

----

<a name="getLanguage"></a>

### getLanguage

Return the language set 

#### Usage

```
$language->getLanguage();
```

#### Parameters

Returns `array`

----

<a name="save"></a>

### save

Saves the language to a file 

#### Usage

```
$language->save(string|null $file);
```

#### Parameters

 - `string|null $file` - The file to save to

Returns `this`

#### Example

```
$language->save();
```

----

<a name="translate"></a>

### translate

Sets the translated value to the specified key 

#### Usage

```
$language->translate(*string $key, *string $value);
```

#### Parameters

 - `*string $key` - The translation key
 - `*string $value` - The default value if we cannot find the translation

Returns `this`

#### Example

```
$language->translate('foo', 'foo');
```
