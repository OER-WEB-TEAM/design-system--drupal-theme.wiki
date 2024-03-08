## Multiple Implementations
<img src="https://github.com/OER-WEB-TEAM/design-system--drupal-theme/assets/56647386/bc56ab08-4096-4c22-b233-d0ddbf256de8" align="right" />

As mentioned in the [Overview](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/wiki/Overview#solution) section, different technologies and best practices are baked together to produce our Design-System.

The result, is a handbook on how to approach the problem of web-development in a large reality where many technologies are used. Structurally, other than the Bootstrap and USWDS, the Design-System has no dependency, and each part is built on plain HTML, CSS, and Vanilla JavaScript. Therefore architecture is made unaware of the future deployment environment: this means that it can be factored into whichever technology environment is used by any web-shop. 

In our case, most of our websites/applications are built and hosted through Drupal CMS, with some implementations being carried out in ReactJS (a popular JavaScript library).

Our [https://styleguide.od.nih.gov/](https://styleguide.od.nih.gov/) website - built in Drupal - explains how to implement the Design-System on other Drupal installations. However, nothing prevents you from reading through the design principles, and apply them to any other reality you want.
<br><br><br><br>

## Drupal Architecture
On Drupal, our Design-System takes the form of a installable theme. This is how the structure works:
<div align="center">

![image](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/assets/56647386/54bb8ad2-bd3e-45b0-a181-18535e491890)

</div>
Bootstrap + NIHOD5 _are_ the Design-System, whereas NIHOD5 Subtheme is the variation a web-developer may need for their website. We will go in depth for each of these.