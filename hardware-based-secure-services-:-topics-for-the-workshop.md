This page is gathering the items that the hardware-based secure services community group should address during the workshop in London. this is not an agenda, but a serie of topics that must we addressed in a way or in another. 


# use case
## citizen identity
in few words : be able to re-use citizen identity schemes in order to authenticate to government or citizen services. 

European reference : eIDAS solution [http://www.europarl.europa.eu/sides/getDoc.do?pubRef=-//EP//TEXT+TA+P7-TA-2014-0282+0+DOC+XML+V0//EN]

US reference : PIV [https://en.wikipedia.org/wiki/FIPS_201]

## hardware backed crypto
in few words : be able to have web crypto operations running in protected environements. 

## payment solution
in few words : make sure the envisaged web payment solution, can get benefit of the TEE or SE based payement applications.

## transportation
in few words : reusing an identity built for mobility, to enter multi-modal services

## IoT
in few words : using things services for data management
Note : sensor API is under development in W3C

## credential management
in few words : getting rid of password, using 2FA is a possible way to make the web more secure, another track could be to enforce protaction around password management on the web. 

# Aside : positioning with respect to web authentication wg work
## objectif of web authentication WG
## what overlaps, what does not

# technical requirements for secure services integration
## presence of hardware based token in devices (SE, eSE, TEE, TPM, ...)
## required abstraction layer (aka, service invokation whetever in the hardware token implementing it)
## integration into platforms (physical layers, ..)
## existing communication channels (BLE, USB)


# technical challenges
## Same origin policy
## Access control under user control
## integration in the open web platform (despite different physical links)

# security considerations
## user perspective
## service provider perspective

# privacy considerations

# ressources and biblio
## Web Cryptography Next Step https://www.w3.org/2012/webcrypto/webcrypto-next-workshop/report.html 
executive summary : 
Today on the Web, users typically use weak passwords across multiple sites, making them increasingly vulnerable to phishing and data breaches. To support high-value transactions on the Web, we must improve the security and usability of user authentication. Open standards for both two-factor authentication and the use of cryptographic material for authentication would make the Web more secure. Such secure cryptographic material is naturally stored on hardware tokens such as smartcards and USB dongles that are currently difficult to interface with Web application development.

Attendees at the packed workshop spent two days discussing the future of W3C standardization in this space, reaching a number of tentative conclusions: Authentication on the Web should be standardized, Hardware tokens should be included in scope, The right level of abstraction ("box") should support a wide diversity of use-cases without bias toward any particular method.

Fulfilling these conclusions is easier said than done, but the W3C has committed to making progress on these topics. A discussion for one or more Recommendation-track charters has commenced in the Web Security Interest Group. The Web Cryptography Working Group is expected to finish its current deliverables by early 2015 and will need to re-charter; the Web Application Security Working Group will also be rechartering during this timeframe.

The workshop operated through a series of panel presentations, each followed by lively whole-room discussion. See https://www.w3.org/2012/webcrypto/webcrypto-next-workshop/Overview.html#schedule