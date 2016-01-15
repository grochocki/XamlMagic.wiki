Features
==========
* Format XAML markup with the push of a button.

<img src="http://i.imgur.com/4gHtXTX.png" alt="Context Menu" />

* Sort attributes based on following rules:
  * x:Class
  * XML Namespaces
    * WPF built-in namespaces
    *  User defined namespaces
  * Key, Name or Title attributes
    * x:Key
    * x:Name
    * Title
  * Grid or Canvas related attached layout attributes
    * Numeric layout attributes Width/MinWidth/MaxWidth
    * Height/MinHeight/MaxHeight
    * Margin
  * Alignment related attributes HorizontalAlignment/ContentHorizontalAlignment
    * VerticalAlignment/ContentVerticalAlignment
    * Panel.ZIndex
  * Other attributes
* Short attributes tolerance
  * When an element contains 2 or less than 2 attributes, line break is not applied for * better readability
* Special characters(e.g., &) are preserved
* Respect "significant" whitespace situation
  * No new linefeed will be added to <Run/>, if it is immediately following *another element to prevent the rendering of unexpected space

<table>
<tbody>
<tr>
<th width="350">Significant Whitespace between &lt;Run/&gt;<br>
</th>
<th>&nbsp;</th>
<th width="350">No Whitespace between &lt;Run/&gt;</th>
</tr>
<tr>
<td><img src="http://xamlstyler.codeplex.com/download?DownloadId=156790" alt="" width="125" height="72"></td>
<td>&nbsp;vs</td>
<td><img src="http://xamlstyler.codeplex.com/download?DownloadId=156789" alt="" width="84" height="78"></td>
</tr>
<tr>
<td>
<div>
<pre><span>&lt;</span><span>TextBlock</span><span>&gt;</span><br>  <span>&lt;</span><span>Run</span><span>&gt;</span>A<span>&lt;</span><span>Run</span><span>&gt;</span><br>  <span>&lt;</span><span>Run</span><span>&gt;</span>B<span>&lt;</span><span>Run</span><span>&gt;</span><br><span>&lt;/</span><span>TextBlock</span><span>&gt;</span><br></pre>
</div>
</td>
<td>&nbsp;vs</td>
<td>
<div>
<pre><span>&lt;</span><span>TextBlock</span><span>&gt;</span><br>  <span>&lt;</span><span>Run</span><span>&gt;</span>A<span>&lt;</span><span>Run</span><span>&gt;</span><span>&lt;</span><span>Run</span><span>&gt;</span>B<span>&lt;</span><span>Run</span><span>&gt;</span><br><span>&lt;/</span><span>TextBlock</span><span>&gt;</span><br></pre>
</div>
</td>
</tr>
</tbody>
</table>

* Indent XAML markup based on indentation settings available under Options > Text Editor > XAML > Tabs

<img src="http://i.imgur.com/N4I5C5W.png" alt="XAML Options" />

* XAML Magic specific options:
  * Define your own attribute ordering rules
  * Define your own attribute line break rules
  * Markup extension formatting
  * Automatically reformat XAML file on saving

<img src="http://i.imgur.com/khCcHF6.png" alt="XAML Magic Settings" />
  
* Import/Export XAML Magic settings

<img src="http://i.imgur.com/3o6VMg9.png" alt="Export Settings" />