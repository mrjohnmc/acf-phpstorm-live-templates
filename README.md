# ACF PhpStorm Live Templates

This repository contains a collection of Live Templates for PhpStorm, that let you easily register ACF and ACF Pro fields via PHP in your WordPress Project.



## Installation

Just copy this file to your PhpStorm Live Templates directory.

Use the following link to find out where that is located on your system:

https://www.jetbrains.com/help/phpstorm/directories-used-by-the-ide-to-store-settings-caches-plugins-and-logs.html

## Usage

Inside any PHP file, type the snippet name (e.g. `acftext`)  
and press <kbd>Tab</kbd> to insert a complete ACF field array.

Example:

Typing:

```
acftext
```

Will expand to:

```php
[
    'key'               => 'field_name_of_field',
    'label'             => 'Name of Field',
    'name'              => 'name_of_field',
    'type'              => 'text',
    'instructions'      => '',
    'required'          => 0,
    'conditional_logic' => 0,
    'wrapper'           => [
        'width' => '',
        'class' => '',
        'id'    => '',
    ],
    'default_value' => '',
    'placeholder'   => '',
    'prepend'       => '',
    'append'        => '',
    'maxlength'     => '',
    'readonly'      => 0,
    'disabled'      => 0,
]
```

---

## Field Matrix

A quick overview of all available snippet names:

| Snippet Name     | Field Type             |
|------------------|------------------------|
| `acftext`        | Text                   |
| `acfta`          | Textarea               |
| `acfcb`          | Checkbox               |
| `acfradio`       | Radio                  |
| `acfselect`      | Select                 |
| `acfnf`          | Number                 |
| `acfem`          | Email                  |
| `acfurl`         | URL                    |
| `acfpw`          | Password               |
| `acfpost`        | Post Object            |
| `acfplink`       | Page Link              |
| `acfrel`         | Relationship           |
| `acftax`         | Taxonomy               |
| `acfuser`        | User                   |
| `acfwysiwyg`     | WYSIWYG Editor         |
| `acfoem`         | oEmbed                 |
| `acffile`        | File                   |
| `acfimg`         | Image                  |
| `acfgal`         | Gallery                |
| `acflink`        | Link                   |
| `acfbtngroup`    | Button Group           |
| `acfrange`       | Range Slider           |
| `acfgooglemap`   | Google Map             |
| `acfdate`        | Date Picker            |
| `acfdatetime`    | Date/Time Picker       |
| `acftime`        | Time Picker            |
| `acfaccordion`   | Accordion              |
| `acfcolor`       | Color Picker           |
| `acfclone`       | Clone                  |
| `acfgroup`       | Group                  |
| `acfrepeater`    | Repeater               |
| `acfflex`        | Flexible Content       |
| `acftab`         | Tab                    |
| `acfmsg`         | Message                |

---

## License

MIT License  
Free for everyone — commercial or personal use.

---

## Contributing

PRs are welcome!  
If you want more templates added, open an issue or request them here on GitHub.