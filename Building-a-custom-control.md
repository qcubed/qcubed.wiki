This tutorial will help you build a custom address widget that displays a static google map and the address.
You can use a single Location object:
```
CREATE TABLE `Location` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `address` varchar(50) NOT NULL,
  `city` varchar(50) NOT NULL,
  `state` int(10) unsigned NOT NULL,
  `zip` varchar(10) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `state` (`state`),
  CONSTRAINT `state_fk` FOREIGN KEY (`state`) REFERENCES `State_type` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
```
Or individual parameters for `$strAddress`,`$strCity`,`$intState`,`$strZip`.

I will be demonstrating the first in the sample code, since it is more concise.

Bonus! Here is the State_type table I use
```
CREATE TABLE `State_type` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL,
  `short_name` varchar(2) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`),
  UNIQUE KEY `short_name` (`short_name`)
) ENGINE=InnoDB AUTO_INCREMENT=59 DEFAULT CHARSET=latin1;

INSERT INTO `State_type` VALUES ('1', 'Alabama', 'AL'), ('2', 'Alaska', 'AK'), ('3', 'Arizona', 'AZ'), ('4', 'Arkansas', 'AR'), ('5', 'California', 'CA'), ('6', 'Colorado', 'CO'), ('7', 'Connecticut', 'CT'), ('8', 'Delaware', 'DE'), ('9', 'District of Columbia', 'DC'), ('10', 'Federated States of Micronesia', 'FM'), ('11', 'Florida', 'FL'), ('12', 'Georgia', 'GA'), ('13', 'Guam', 'GU'), ('14', 'Hawaii', 'HI'), ('15', 'Idaho', 'ID'), ('16', 'Illinois', 'IL'), ('17', 'Indiana', 'IN'), ('18', 'Iowa', 'IA'), ('19', 'Kansas', 'KS'), ('20', 'Kentucky', 'KY'), ('21', 'Louisiana', 'LA'), ('22', 'Maine', 'ME'), ('23', 'Marshall Islands', 'MH'), ('24', 'Maryland', 'MD'), ('25', 'Massachusetts', 'MA'), ('26', 'Michigan', 'MI'), ('27', 'Minnesota', 'MN'), ('28', 'Mississippi', 'MS'), ('29', 'Missouri', 'MO'), ('30', 'Montana', 'MT'), ('31', 'Nebraska', 'NE'), ('32', 'Nevada', 'NV'), ('33', 'New Hampshire', 'NH'), ('34', 'New Jersey', 'NJ'), ('35', 'New Mexico', 'NM'), ('36', 'New York', 'NY'), ('37', 'North Carolina', 'NC'), ('38', 'North Dakota', 'ND'), ('39', 'Northern Mariana Islands', 'MP'), ('40', 'Ohio', 'OH'), ('41', 'Oklahoma', 'OK'), ('42', 'Oregon', 'OR'), ('43', 'Palau', 'PW'), ('44', 'Pennsylvania', 'PA'), ('45', 'Puerto Rico', 'PR'), ('46', 'Rhode Island', 'RI'), ('47', 'South Carolina', 'SC'), ('48', 'South Dakota', 'SD'), ('49', 'Tennessee', 'TN'), ('50', 'Texas', 'TX'), ('51', 'Utah', 'UT'), ('52', 'Vermont', 'VT'), ('53', 'Virgin Islands', 'VI'), ('54', 'Virginia', 'VA'), ('55', 'Washington', 'WA'), ('56', 'West Virginia', 'WV'), ('57', 'Wisconsin', 'WI'), ('58', 'Wyoming', 'WY');
```

## Creating the panel

Create a new file in `/includes/qcubed/controls/` called QAddressPanel.class.php.

```php
<?php
class QAddressPanel extends QPanel {
    /* @var Location The address to display. */
    protected $objLocation;

    public function __construct($objParentObject, Location $objLocation, $strControlId = null){
        parent::__construct($objParentObject, $strControlId);
        $this->objLocation = $objLocation;
    }
    public function GetControlHtml(){
        // For sending to Google
        $mapAddress = htmlentities($this->objLocation->Address."+".$this->objLocation->City."+".StateType::ToShortName($this->objLocation->State)."+".$this->objLocation->Zip);
	return sprintf('<div id="%s" style="overflow: hidden;position:relative;"><a href="https://maps.google.com/maps?hl=en&amp;q=%s"><img src="http://maps.googleapis.com/maps/api/staticmap?markers=size:small%7Ccolor:0x005291%7C%s&amp;size=100x100&amp;sensor=false" alt="%s" class="location-image" /></a> <address>%s<br />%s, %s %s</address></div>',
	    $this->strControlId,
	    $mapAddress,
	    $mapAddress,
	    $this->strText,
	    $this->objLocation->Address,
	    $this->objLocation->City,
	    StateType::ToShortName($this->objLocation->State),
	    $this->objLocation->Zip
	);
    }
}
?>
```

## Using the panel

You can now use this control in your QForms and other QPanels.

```php
$objLocation = Location::Load(1);
$pnlAddressDisplay = new QAddressPanel($this, $objLocation);
$pnlAddressDisplay->Render();
```

## Wrapping up

You may want to tweak this to your liking, definitely add some CSS to it, and maybe use different states. But you have now created a reusable component and can apply these concepts to any UI widget you can think of.