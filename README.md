# Auto Minicart Open Module

## Overview
The Auto Minicart Open module automatically opens the minicart when products are added to the cart, providing an enhanced user experience and immediate feedback to customers.

## Features
- Automatic minicart opening
- Configurable delay settings
- Smooth animations
- Mobile-responsive behavior
- Customizable triggers
- Performance optimization

## Installation
1. Copy the module files to your Magento installation
2. Run `php bin/magento module:enable AutoMinicartOpen`
3. Run `php bin/magento setup:upgrade`
4. Run `php bin/magento setup:di:compile`
5. Run `php bin/magento setup:static-content:deploy`

## Configuration
Navigate to **Admin Panel > Stores > Configuration > Auto Minicart Open** to configure module settings.

## Usage
The module works automatically once installed and configured. No additional setup is required for basic functionality.

## Configuration Options
- **Enable/Disable**: Toggle the auto-open feature
- **Delay**: Set the delay before opening the minicart
- **Animation Duration**: Configure the opening animation speed
- **Mobile Behavior**: Customize behavior on mobile devices
- **Trigger Events**: Select which events trigger the minicart opening

## Features
- Automatic minicart opening on product add
- Configurable delay and animation settings
- Mobile-optimized behavior
- Smooth CSS transitions
- Performance-optimized implementation
- Customizable trigger events

## Support
For support and questions, please contact the development team.

## Version
Current version: 1.0.0

## Compatibility
- Magento 2.4.x
- PHP 8.1+ 