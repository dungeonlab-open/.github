# DG-LAB Open Protocols and Open-Source Projects: Commercial Use and Safety Notice

[简体中文](https://github.com/dungeonlab-open/.github/blob/main/DG-LAB_LICENSE_CN.md)

## 1. Scope

DG-LAB welcomes individual developers, teams, and businesses to use the publicly available protocols and open-source projects to develop compatible applications, services, and other products for DG-LAB devices.

This notice covers the following public materials and projects:

1. [DG-LAB Bluetooth Protocol Documentation](https://github.com/dungeonlab-open/dglab-bluetooth-protocol).
2. [DG-LAB Python SDK](https://github.com/dungeonlab-open/dglab-kit-python).
3. [DG-LAB TypeScript SDK](https://github.com/dungeonlab-open/dglab-kit).
4. [DG-LAB WebSocket Server](https://github.com/dungeonlab-open/dglab-websocket-server).
5. Other public protocols and open-source projects that DG-LAB explicitly includes in this notice in the future.

The scope of each license is governed by the license and applicable version specified in the relevant files and project. Third-party materials, trademarks, logos, images, and other content with separate rights notices are governed by their respective terms.

This notice is intended to help developers understand commercial use, safety requirements, and the boundaries of responsibility. **It does not alter the rights already granted to developers under existing open-source licenses or applicable law.**

## 2. Commercial Licensing

### 2.1 General Principles

Subject to the applicable licenses and laws, individuals, teams, and businesses may use the protocol documentation and open-source projects covered by this notice in free or paid products, applications, and services.

For licensed use of the public materials and code listed above, developers:

- Do not need to request a commercial license from DG-LAB in advance.
- Do not need to register or notify DG-LAB of their products.
- Do not need to pay DG-LAB a licensing fee or share revenue with DG-LAB.
- Do not automatically enter into a partnership, agency, joint operation, or certification relationship with DG-LAB solely by using the public protocols or open-source code.

These principles do not change any applicable license conditions, such as attribution, retention of notices, or provision of source code.

### 2.2 Licenses for Individual Projects

The following projects may be used for commercial and non-commercial purposes under their respective licenses:

- [Bluetooth Protocol Documentation](https://github.com/dungeonlab-open/dglab-bluetooth-protocol): CC BY 4.0.
- [Python SDK](https://github.com/dungeonlab-open/dglab-kit-python/blob/main/LICENSE): GPL-3.0.
- [TypeScript SDK](https://github.com/dungeonlab-open/dglab-kit/blob/main/LICENSE): GPL-3.0.
- [WebSocket Server](https://github.com/dungeonlab-open/dglab-websocket-server/blob/main/LICENSE): GPL-3.0.

## 3. Independent Development and Brand Use

Third-party developers are independently responsible for their own applications, websites, services, fees, content, customer service, after-sales support, and complaint handling.

Developers may accurately state that their products are compatible with DG-LAB devices, but should avoid leading users to believe that those products are developed, operated, certified, or recommended by DG-LAB.

Without permission, developers must not use DG-LAB trademarks, logos, product packaging, official imagery, or other brand materials in a manner likely to cause confusion. For example, developers should not use the DG-LAB logo as the icon or splash screen branding of a third-party application in a way that implies it is an official application.

When using DG-LAB device names in third-party products to describe compatibility, developers should do so accurately and only as necessary. They must not make false claims or impersonate DG-LAB.

## 4. Lawful Operation and User Protection

Developers should comply with the laws, regulations, and platform rules applicable where they operate, where they provide services, and in any other relevant jurisdiction. They are responsible for their own products, services, and business activities.

When adult devices or adult interactive features are involved, developers should take appropriate measures under applicable law and product age requirements to prevent use by minors.

Developers should respect users' autonomy and privacy. Device control should be carried out with the wearer's consent, and no one should be forced to use a device. The wearer should be able to stop use or withdraw consent at any time.

## 5. Nature of the Safety Guidance

DG-LAB devices may produce electrical pulses, vibrations, or other forms of physical stimulation. Connection, automatic control, and remote control features in third-party applications may increase the risk of unintended output or of users being unable to stop the device promptly.

Sections 6 through 9 cover safety notices and warnings, device safety controls, privacy and data security, and safety updates and incident handling. They are provided for developers to consider during design, testing, and operation, and do not change the authorization terms of licenses such as GPL or CC BY. Developers should still comply with applicable law, relevant product rules, and any valid obligations separately agreed with users or service providers.

This guidance cannot account for every risk. Following it does not mean that products or services developed by third parties are guaranteed to be safe or that they have received official DG-LAB certification.

## 6. Safety Notices and Warnings

Developers should provide users with clear, easily accessible safety notices for the device models and accessories they support. These notices should identify who must not use the device, prohibited body areas, unsafe actions, and how to stop the device.

Before first using a relevant model or accessory, the wearer should be able to review this information. Complete safety notices and manuals should remain readily accessible during use. Developers should decide how to present the information based on their product and its usage risks.

Specific safety warnings are subject to the current safety notices and manuals for the relevant models and accessories officially published by DG-LAB.

Links to safety notices for individual devices:

- [Coyote Safety Notes](https://github.com/dungeonlab-open/dglab-bluetooth-protocol/blob/main/safety-notices/coyote.md)
- [Civet Safety Notes](https://github.com/dungeonlab-open/dglab-bluetooth-protocol/blob/main/safety-notices/civet.md)
- [Opossum Safety Notes](https://github.com/dungeonlab-open/dglab-bluetooth-protocol/blob/main/safety-notices/opossum.md)
- [Leoprage Wand Safety Notes](https://github.com/dungeonlab-open/dglab-bluetooth-protocol/blob/main/safety-notices/leoprage-wand.md)

## 7. Device Safety Controls

Developers should take appropriate safety measures based on their product's features and the capabilities of the device:

- Obtain the wearer's consent for device output and remote or automatic control. The wearer should be able to control the output, stop it, or withdraw consent at any time.
- Set and respect an intensity limit acceptable to the wearer. Start output at a low intensity and adjust it gradually. Do not bypass the device's built-in safety protections.
- Consider disconnections, reconnections, and device malfunctions. Take reasonable measures to prevent unintended output and tell the wearer how to stop the device if the application fails.
- Conduct necessary safety verification based on actual use before launch and before significant changes involving device control.

## 8. Privacy and Data Security

Developers should process user information, device data, and other potentially private information in accordance with applicable law and business needs. They should explain how such information is collected and used and obtain user authorization when required.

Developers should take appropriate measures to protect data, restrict device control permissions, and prevent unauthorized access and control.

## 9. Safety Updates and Incident Handling

### 9.1 Monitoring Safety Updates

Developers should follow official safety notices, manuals, and safety announcements for the devices they support and keep up to date with safety updates relevant to their products.

DG-LAB may publish safety notices or updates through public channels, but does not promise to notify every third-party developer individually.

When safety requirements change in a way that materially affects users, developers should notify affected users appropriately. If a safety warning requires use to stop, developers must not rely solely on users clicking an acknowledgment to continue use.

### 9.2 Malfunctions and Safety Incidents

In the event of loss of device control, risk of personal injury, abnormal output, or a data breach, developers should prioritize user protection, safely disable the features that pose a risk, and fulfill any notification and reporting obligations required by applicable law.

If an incident may involve DG-LAB devices, protocol documentation, or official services, developers may privately report the device model, software and firmware versions, and relevant facts about the issue through contact details officially provided by DG-LAB, and leave their contact information.

Do not upload users' private content, account credentials, access tokens, or other sensitive information that could identify users to public discussion areas.

## 10. Boundaries of Responsibility and Responses to Violations

Third-party developers are independently responsible for the applications, services, content, fees, data processing, and user support that they develop, modify, or operate, and should assess the risks introduced by their products. Developers must make their own arrangements for any servers or relay services required by third-party applications; DG-LAB does not provide them.

Unless otherwise agreed in writing, DG-LAB does not officially certify, individually review, or continuously supervise third-party products merely because those parties use the public protocols or open-source code.

To the extent permitted by applicable law, the relevant protocol documentation and open-source software are provided under their respective licenses. DG-LAB does not guarantee that they will satisfy every third-party use, or that third-party products or services will be safe, continuously available, or lawful.

Any limitation of liability in this notice applies only to the extent permitted by applicable law.

Where DG-LAB is aware of a clear risk of unlawful activity, a significant safety risk, or impersonation of DG-LAB, it may take appropriate measures in accordance with law, such as declining additional cooperation, requesting that infringement stop, or seeking other lawful remedies.

For rights already obtained under open-source licenses, any action taken is subject to the applicable licenses, law, and any valid agreements actually in place between the parties.

For other cooperation inquiries, please contact [service@dungeon-lab.com](mailto:service@dungeon-lab.com) or QQ 3849540080.
