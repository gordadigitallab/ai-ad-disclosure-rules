# AI model disclosure rules for fashion ads

Four tables. The first lists the laws that ask for a label when an ad or image contains AI-generated people or AI-changed products: New York, Pennsylvania, California and the European Union. The second goes country by country, from Germany to Japan. The third shows how Google, Meta, Amazon, TikTok and Zalando handle an AI label: as a setting, on the picture, or inside the file. The fourth says which stores accept product photos with AI models, from Amazon and Etsy to Myer. Every row links to the page of the authority, the ad body, the platform or the store. After them come our own tests of what Shopify and WooCommerce do to the mark inside the file.

The laws and the platform pages were last read on December 27, 2026, the country pages on December 28, the store pages on one of those two days, Amazon's again on December 29. This is general information, not legal advice.

## The laws

| Place | Law | Applies from | Covers | Asks for |
|---|---|---|---|---|
| New York | [General Business Law § 396-b](https://www.nysenate.gov/legislation/laws/GBS/396-B) | June 9, 2026 | Ads with a synthetic performer, when the business behind the ad knows it. Audio-only ads and pure translation are left out. Expressive works have their own exception. | A conspicuous disclosure in the ad. No exact words are set. |
| Pennsylvania | [Act 99 of 2026](https://www.palegis.us/WU01/LI/LI/US/HTM/2026/0/0099..HTM) | December 21, 2026 | Ads where content made or significantly changed by AI gives a false idea of the nature, origin or authenticity of the goods or services. Text alone, parody and evident fiction are left out. | A clear and conspicuous disclosure whenever the AI content is first shown, in the same medium and, where technically possible, hard to remove. |
| California | [SB 1050, Business and Professions Code § 17610](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB1050) | January 1, 2027 | Ads that prominently include a synthetic performer, either a digital figure or a voice. The law describes an ad as an audio, video or audiovisual message, “digital communication, or other representation”. There are exceptions for expressive works and for AI used only for translation or accessibility features. | A clear and conspicuous disclosure in words close to the law's own. |
| European Union | [AI Act, Article 50(4)](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50) | August 2, 2026 | Image, audio or video that counts as a deep fake: made or changed by AI, and people would wrongly take it for real. It isn't limited to ads. | A disclosure at the latest when people first see or hear it. No exact words are set. |

The same data is in [rules.csv](rules.csv).

## Country by country

In the EU one rule applies to every member country: a realistic AI person needs a visible label when people would take the image for a real photo. The rows for EU countries show what the national authority or ad body adds to it. A label never excuses a wrong picture. In every country here, the product has to look like the one that's shipped.

<!-- countries: start -->
| Country | Label for AI people | What the page says | Wording or place |
|---|---|---|---|
| Germany | EU rule | No extra German label. The federal regulator gives [an ad video with an AI influencer](https://www.bundesnetzagentur.de/DE/Fachthemen/Digitales/KI/4_Transparenzpflichten/Leitlinien/artikel.html) as an example of what needs one. The Wettbewerbszentrale, which acts against unfair ads, looked at [a realistic AI woman selling swimwear](https://www.wettbewerbszentrale.de/wp-content/uploads/2026/07/2026_07_Leitfaden_KI_generierte_inhalte_version2.pdf) and advises a label to be safe. It says courts haven't settled the question yet. | Not set. The Wettbewerbszentrale recommends German words if you aren't sure, so “KI” instead of “AI”. |
| France | EU rule | The duty covers every channel and not only social media, [the minister for AI told the Senate in spring 2026](https://www.senat.fr/questions/base/2026/qSEQ26041070S.html). [The ad body ARPP's guide of August 3, 2026](https://www.arpp.org/wp-content/uploads/2026/08/030826-FICHE-PRATIQUE-ETIQUETAGE-IA-VF.pdf) sees no exception for ads. “Photographie retouchée” is a different label, for photos of real models whose body was changed in editing. | Not set. The ad body suggests “Image générée par IA” or “Personnage généré par IA”. The minister named “images virtuelles” for ads made with AI. |
| Italy | EU rule | [The ad industry's guidelines of December 17, 2026](https://www.iap.it/wp-content/uploads/2026/12/LINEE-GUIDA-SULLIMPIEGO-DI-CONTENUTI-GENERATI-O-MODIFICATI-MEDIANTE-SISTEMI-DI-IA.pdf) say an invented person who could pass for a real one needs the label, even if the product is shown correctly. An AI person who says “I tried it” is misleading. | An icon or a short text inside the image, for example “immagine generata dall'IA” or “personaggio generato dall'IA”. A hashtag alone isn't enough. |
| Spain | EU rule | The Spanish AI bill lapsed when [parliament was dissolved](https://www.boe.es/boe/dias/2026/10/06/pdfs/BOE-A-2026-20742.pdf) in October 2026, and the EU rule applies without it. [The national AI agency](https://aesia.digital.gob.es/es/recursos/ria-articulo-50-faqs-directrices-sobre-transparencia) says a company stays responsible when freelancers or contractors run the AI for it. | Not set. |
| Netherlands | EU rule | [The Dutch ad body](https://www.reclamecode.nl/nieuws-agenda/nieuws/nieuwe-europese-regels-voor-ai-content-in-reclame/) says there's no general duty to tell people that AI was used. The label is for images people would take for real, in the image or right next to it. | Not set. Its sample is “De persoon in deze reclame is met behulp van AI gegenereerd”. “Digitally created” may not be clear enough. |
| Denmark | EU rule | [The official guide](https://digst.dk/media/hgibivki/maerkning-og-oplysning-om-brug-af-ai-1.pdf) says an ad with a simulated person doesn't get the lighter rule for art. From January 1, 2027, [a realistic digital copy of a real person](https://www.retsinformation.dk/eli/lta/2026/1302) also needs that person's consent. | Not set. |
| Sweden | EU rule | [The regulator](https://pts.se/ai/ai-forordningen/transparensregler/) points to the EU's icons and accepts another label if it meets the requirements. | Not set. |
| Norway | Only for real people whose body was changed | The EU rule [doesn't generally apply there yet](https://nkom.no/ki/regulering/nye-krav-til-ki-merking-i-eu--hva-betyr-dette-for-norge), but it can reach a Norwegian business whose images are used in the EU. Norway has its own mark for retouched ads. [The consumer authority](https://www.forbrukertilsynet.no/vi-jobber-med/merking-av-retusjert-reklame/ofte-stilte-sporsmal-om-retusjert-reklame) says today's law doesn't ask for it when the whole body was made with AI. If you change a real model's shape, size or skin, with AI or anything else, you need it. | [The official mark](https://www.forbrukertilsynet.no/english/the-norwegian-consumer-authoritys-guideline-on-labelling-retouched-advertising), about 7% of the picture. Removing one pimple is enough to need it. |
| United Kingdom | No AI rule for ads | The ad regulator, [the ASA](https://www.asa.org.uk/advice-online/use-of-generative-artificial-intelligence-ai.html), says it would be unlikely to ask for an AI disclosure unless leaving it out would materially mislead a consumer. | Not set. |
| Canada | No federal label law | The federal government says [Canada doesn't currently require it](https://ised-isde.canada.ca/site/ised/en/have-your-say-advancing-ai-transparency-canada/enhancing-trust-artificial-intelligence-through-increased-transparency). The Competition Bureau tells sellers not to use [pictures that differ from the product](https://competition-bureau.canada.ca/en/deceptive-marketing-practices/types-deceptive-marketing-practices/false-or-misleading-representations-and-deceptive-marketing-practices). For AI influencers, [the ad industry's guidelines](https://adstandards.ca/wp-content/uploads/Ad-Standards-Influencer-Marketing-Disclosure-Guidelines-2025-10-08.pdf) call a label best practice. | In Quebec, [text placed inside an image](https://www.oqlf.gouv.qc.ca/francisation/entreprises/Guide_Medias-sociaux_2025.pdf) has to be in French too if you do business there. |
| Australia | We found no label law | [The consumer regulator](https://www.accc.gov.au/business/advertising-and-promotions/false-or-misleading-claims) tells businesses to clearly disclose where images were made or enhanced with AI. [The government's voluntary guide](https://www.ai.gov.au/staying-safe-and-responsible/essential-ai-practices/be-clear-about-ai-use) says it may not be necessary every time. The ad industry has a new code from May 1, 2027. [Its practice note](https://info.marketingassociation.au/hubfs/442003138/Codes/Code%20of%20Ethics%20Practice%20Note%20FINAL1.1%202026.pdf) says AI photos that resemble authentic people (“deepfakes”) are likely to break the rule against misleading ads. It doesn't say whether a label is enough. | Not set. |
| New Zealand | We found no label law | [The ad body's guidance of September 2026](https://asa.co.nz/wp-content/uploads/2026/09/Guidance-Note-on-AI-use-in-advertising-August-2026.pdf) doesn't expect a label on every ad made with AI. It lists a realistic AI person promoting a product among the cases where one may be right. [The Commerce Commission](https://www.comcom.govt.nz/business/your-obligations-as-a-business/ai-guidance-for-businesses/ai-and-the-fair-trading-act/) says the ban on misleading conduct covers AI images. | Its samples include “AI-generated image” and “AI-generated person”. |
| South Korea | When the AI person recommends the product | Since June 1, 2026, [the Fair Trade Commission's guideline](https://www.law.go.kr/LSW/admRulInfoP.do?admRulSeq=2100000280130) has asked for a clear note when a realistic AI person recommends or endorses a product. It doesn't say whether a model who only wears the garment counts. | Its example for photos is 가상인물, “virtual person”, placed close to the person. |
| India | On large social platforms, and in the ad industry's code | Large social platforms have to [ask whether an upload was made with AI](https://www.meity.gov.in/static/uploads/2026/02/550681ab908f8afb135b0ad42816a1c9.pdf), and label it if it was. [The ad industry's guidelines](https://www.ascionline.in/wp-content/uploads/2026/09/Guidelines-for-Responsible-Labelling-of-Synthetically-Generated-Content-in-Advertising.pdf), published in September 2026 and in force three months later, want a label when the AI content materially influences the decision to buy and people would be misled without it. Their first example is an AI influencer. | The platform's label, or words such as “created using AI”. |
| Japan | We found no rule about AI people in ads | [The general ban on misleading representations](https://www.caa.go.jp/policies/policy/representation/fair_labeling/representation_regulation/misleading_representation/) still applies: a picture can't make the product look much better than it is. | Not set. |
<!-- countries: end -->

The same data is in [countries.csv](countries.csv). In plain words, with what a brand can do about it: [AI fashion models, label rules by country](https://gordadigitallab.com/ai-model-label-rules-by-country/).

## How ad platforms and shops handle the AI label

Four ad platforms now have their own setting that shows a label on the ad. Google and Meta say they also label some images themselves. For an image made outside their tools, switch the label on yourself and don't count on them to notice. A studio or agency can put the tag in the file, but not press the button in someone else's account.

| Where the image goes | Label people can see | Mark inside the file |
|---|---|---|
| Google Shopping and Google Ads | Setting: Manage AI label, in [Merchant Center](https://support.google.com/merchants/answer/17231950) and [Google Ads](https://support.google.com/google-ads/answer/17140115). The label then shows on ads aimed at the EU, India, South Korea, Türkiye, Vietnam, California, New York and Pennsylvania. Your own AI label on the image is [allowed since July 2026](https://support.google.com/adspolicy/answer/17257106), on product images too. [Other added text](https://support.google.com/merchants/answer/12158684) still gets them disapproved. Google may also label an image itself in some cases, and says a label "might impact whether this content appears on some experiences". | [Required](https://support.google.com/merchants/answer/14743464) in product images made with generative AI, for example the IPTC DigitalSourceType value `trainedAlgorithmicMedia`. |
| Facebook and Instagram ads | [Meta says](https://www.facebook.com/business/help/1010479435004531) you may be able to declare AI use in the European region, California, New York, India, Taiwan and South Korea. The label then shows next to the word Ad or Sponsored. Otherwise Meta adds its own when it detects AI, in most cases inside the ad's menu. | Meta looks for markers such as C2PA. [Since June 1, 2026](https://about.fb.com/news/2025/02/gen-ai-transparency-metas-ads-products/) that includes images made with other companies' AI tools. |
| Facebook, Instagram and Threads posts | [Required](https://transparency.meta.com/en-gb/enforcement/taking-action/transparency-for-ai-generated-media/) for photorealistic images and video made or materially edited with AI. On Instagram, turn on ["Add AI label"](https://help.instagram.com/761121959519495) while you create the post. If Meta has already added its own label from the file's metadata, you don't have to. Once Meta detects a post without it, the post no longer appears in Explore, Reels suggestions or Feed recommendations. Accounts that regularly feature an AI-generated person need [a label on the profile or Page](https://help.instagram.com/1555776438852001) as well. | Meta names C2PA and IPTC here. When it finds such metadata, it can add the label itself. |
| Amazon ads | [Option](https://advertising.amazon.com/help/GZZX6RJVMWBVBB6W) when you upload the asset: "Asset includes any AI-generated fictitious person or voice that a customer might think is a real person." Amazon then shows a disclosure in New York and California where it's required. Ads served by a third party need the disclosure in the creative. | Not mentioned on the page we read. |
| Amazon listings | Amazon says it will add its own indicator where applicable. [Amazon staff](https://sellercentral.amazon.com/seller-forums/discussions/t/0149bdb3-2056-42ce-b0bb-9eef94e3d2b8) tell sellers to avoid text on main images. | [Required](https://sellercentral.amazon.com/help/hub/reference/external/G1881) for photorealistic AI-generated people: the keyword `contains-synthetic-performer` in the XMP field `dc:subject`, added before upload. |
| TikTok ads | Switch: ["This ad contains AI-generated content"](https://ads.tiktok.com/help/article/add-disclaimers-to-ads). Copying a campaign resets it. After you submit the ad, you can't change it without changing the image or video. It isn't for Spark ads. A clear caption, watermark or sticker of your own is [accepted too](https://ads.tiktok.com/help/article/tiktok-ads-policy-misleading-and-false-content). Ads with undisclosed AI content are rejected or restricted. | Not mentioned on the pages we read. |
| Zalando, [article images](https://partner.zalando.com/university/article/zalando-image-guidelines) | Not allowed. Images that need a visible label by law aren't accepted either. | Required, as metadata or an invisible watermark. |

Google says on its own page that using its setting doesn't guarantee you comply with the law. For the EU, the European Commission's [guidelines](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) let you rely on a very large platform's labeling tool for what you post there, as long as the label is clear. The responsibility stays with you. The same guidelines say a business outside the EU can be covered too, and name a post on the open internet as one way an image reaches people there.

The same data is in [channels.csv](channels.csv).

## Which stores accept photos with AI models

There's no common rule. Kohl's wants the label on the picture. Zalando, eBay and TikTok Shop allow no text there, and Myer refuses AI images. Etsy and THE ICONIC also want a real photo of the item. A supplier contract may add rules that aren't on the public page.

<!-- stores: start -->
| Store | Photos with AI models | What the page asks for | Page date |
|---|---|---|---|
| Amazon | Yes, with a tag in the file | [The product image guide](https://sellercentral.amazon.com/help/hub/reference/external/G1881) wants the keyword `contains-synthetic-performer` in the XMP field `dc:subject` of every file with a photorealistic AI-generated person, added before upload. [Here's how to add it](https://sellercentral.amazon.com/help/hub/reference/external/GFXHCHYZRGJRBZA5). For adult clothing [the clothing guidelines](https://sellercentral.amazon.com/help/hub/reference/external/G200498950) ask for a main image on a model, on pure white. [Amazon's staff](https://sellercentral.amazon.com/seller-forums/discussions/t/2274fa46-6fda-4b1a-b469-9e4439f45ba7) advise a real product photo there and AI for the other images. Moderators gave two answers about older images in July 2026: [the first](https://sellercentral.amazon.com/seller-forums/discussions/t/33503429-9a8a-4925-bef6-944b4c8ea1ac) said only new uploads need the tag, [the later one](https://sellercentral.amazon.com/seller-forums/discussions/t/0a4cc223-413e-4d1f-b8d7-d614aa047e9a) said to add it to older images too. | Help pages undated. [Announcement](https://sellercentral.amazon.com/seller-forums/discussions/t/aa0aee06-aff4-497a-a4b6-9b2ebe06f715): July 2026 |
| Etsy | Yes, if the picture is true to the product | [The image requirements](https://www.etsy.com/legal/policy/listing-image-requirements/253962679005) want at least one unedited photo of the actual item against a real background for most products. It doesn't have to come first. [The seller handbook](https://www.etsy.com/seller-handbook/article/1522733284810) suggests a note in the description if AI edited the pictures, and warns that a California law may treat listing images as ads from January 1, 2027, so a realistic AI person may need a disclosure. | November 5, 2026 |
| TikTok Shop (US) | Yes, if the picture is true to the product | [The page about AI images](https://seller-us.tiktok.com/university/essay?lang=en&knowledge_id=5892224899909383) doesn't mention AI people. AI may not change the size, the color, the material or the shape. [The listing policy](https://seller-us.tiktok.com/university/essay?lang=en&knowledge_id=3196690250417921) allows no added text or watermark on product images and no digital rendering of a product. For videos and posts [the rules for creators](https://seller-us.tiktok.com/university/essay?lang=en&knowledge_id=491489038501663) ask for a label when AI made or significantly changed the content. | September 24, 2026 |
| eBay | The picture policy doesn't mention AI | [The picture policy](https://www.ebay.com/help/policies/listing-policies/picture-policy?id=4370) allows no added text, no watermarks and no photo that shows the item inaccurately. So a label can't go on the picture. | Not given |
| Kohl's (US) | Yes, with a label on the picture | [The guidelines for vendors](https://link.kohls.com/content/dam/klink/pdfs/Vendor-AI-photography-guidelines.pdf) ask for “AI Generated” in the lower left corner in a small sans-serif font, and a file name that ends in `_GENAI`. A digital copy of a real person needs that person's written consent. | October 5, 2026 |
| THE ICONIC (Australia) | The page has a rule for them | [The image briefs](https://marketplace.zendesk.com/hc/en-us/articles/360003020876-Image-Briefs) give a disclaimer to add at the bottom of the product description when product images are AI-generated. [The page about images](https://marketplace.zendesk.com/hc/en-us/articles/7351746711183-Images) also asks for pictures of the actual product, so shoppers can judge the fabric and the construction. | August 14, 2026 |
| Myer (Australia) | No | [The photography guide for suppliers](https://doc.pep.myer.com.au/doc/MYER%20Online%20Supplier%20Style%20Guide%20-%202026%20-%20FINAL.pdf) takes only actual photos of the product. Generative AI is on its list of images that won't be accepted (page 14). | 2026 |
| Zalando (EU) | Not if the image legally needs a visible label | [The image guidelines](https://partner.zalando.com/university/article/zalando-image-guidelines) allow no AI label or visible watermark on the picture and want an invisible mark in the file. They don't approve or ban AI models by name, so ask first. | December 14, 2026 |
| bol (Netherlands and Belgium) | The product image page doesn't mention AI | [The rules for product images](https://partnerplatform.bol.com/en/idp/rules-for-images) want a main image without a model, but bol says it stopped enforcing its image guidelines in July 2025. [Branded Shelves](https://eu-assets.contentstack.com/v3/assets/blt27f326c486dc0d7d/blt2649b04b4b5de948/6a7d90cb0c743876c8d6f436/Branded_shelves_Aug26_ENG.pdf), one of its ad formats, needs an AI label or watermark in the lower right corner of photorealistic AI images, or the campaign goes offline. | August 2026 (the ad guideline) |
| About You (EU) | The page doesn't mention AI | [The product image page](https://docs.partner.aboutyou.com/user-guide/product-image-requirements) covers sizes, crops and backgrounds. It points to a style guide we haven't read. | Not given |
<!-- stores: end -->

The same data is in [stores.csv](stores.csv). We couldn't read an AI image rule of their own for Walmart, Target, Macy's, David Jones, OTTO or SHEIN, so they aren't here. If you have a link, open an issue. With sizes, backgrounds and what to ask first: [AI image rules by store](https://gordadigitallab.com/marketplace-ai-model-rules/).

## Does Shopify keep the AI tag?

We tested it on December 27, 2026, with a new store and no apps. 11 files went in, 7 of them as product photos, and we downloaded 36 copies.

| What was in the file | Still there after a normal upload |
|---|---|
| IPTC DigitalSourceType, the tag Google requires | 32 of 32 copies |
| `contains-synthetic-performer`, the keyword Amazon requires | 0 of 24 |
| C2PA record, which Meta looks for in ads | 0 of 6 |

Then we cropped two product photos and resized one in Shopify's own media editor. The IPTC tag was gone from all three, in 6 of 6 copies. After "Revert to original" on one of them it was back.

So crop and resize before you upload. For Amazon, use the original file and never a photo saved from the store. Every row is in [shopify-test.csv](shopify-test.csv).

We didn't test apps that compress photos, uploads by CSV or from another program, drawing and AI backgrounds in the editor, or stores with older photos. [Users of Shopify's developer forum](https://community.shopify.dev/t/shopify-cdn-stripping-iptc-metadata-of-images/33886) have reported a lost IPTC tag since May 2026, so check your own store: run `exiftool -s -DigitalSourceType photo.jpg` on the file you uploaded and on the one saved from your live page. The steps for a store owner are on [our Shopify page](https://gordadigitallab.com/shopify-ai-image-tag/).

If Cloudflare Images resizes your photos, look at its `metadata` setting. By [Cloudflare's documentation](https://developers.cloudflare.com/images/optimization/features/#metadata) the default discards XMP metadata, and that's where the IPTC tag is stored. `metadata=keep` preserves it. We read this and didn't test it.

## Does WooCommerce keep the AI tag?

We tested it on December 28, 2026, in a clean shop: WordPress 7.2, WooCommerce 11.4.1, the GD image library, the default theme and no other plugins. Each tagged photo went in twice, because WordPress can make the smaller copies in the browser or on the server. Both gave the same result.

| What we read after the upload | IPTC DigitalSourceType |
|---|---|
| Full-size file of a photo with no side over 2560 pixels | Kept. The file was identical to our upload, byte for byte |
| The nine smaller copies of every photo, the ones shoppers see on the page | Gone from 72 of 72 |
| Full-size file of a 3000 × 4000 photo, which WordPress replaces with a 2560-pixel copy | Gone |
| Full-size file after a square crop in WordPress | Gone, and back after "Restore image" |

So crop before you upload and keep the longest side at 2560 pixels or less. Google for WooCommerce, the plugin that sends products to Merchant Center, takes the full-size file. We read that in [its code](https://github.com/woocommerce/google-listings-and-ads/blob/trunk/src/Product/WCProductAdapter.php) and didn't send a product feed. Every row is in [woocommerce-test.csv](woocommerce-test.csv), and the steps for a shop owner are on [our WooCommerce page](https://gordadigitallab.com/woocommerce-ai-image-tag/).

We didn't test WebP, servers with the Imagick library, plugins that compress images, a CDN, other themes or imports. By [WordPress's own code](https://github.com/WordPress/wordpress-develop/blob/trunk/src/wp-includes/class-wp-image-editor-imagick.php), Imagick leaves IPTC and XMP data in the smaller copies it makes.

## Wording to start from

- **New York:** "This ad features an AI-generated model."
- **Pennsylvania:** "This ad contains content generated or modified with artificial intelligence."
- **California:** "This performance features a synthetic performer." or "No human performer is depicted."
- **European Union:** "AI-generated image", with the letters AI as the largest part. The voluntary [Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content) describes the design and the place on the image, and the Commission offers [free icons](https://digital-strategy.ec.europa.eu/en/policies/eu-icons-labelling-ai-generated-content).

The California lines are close to the wording in the law. The others are our suggestions.

## Open questions

- **Platform labels in New York and California.** New York asks for a conspicuous disclosure and doesn't define the word. California wants wording close to its own, and Meta's label says "AI info". We found no official page that says a platform's own label is enough.
- **Still images in California.** The law's definition of an ad names audio, video and audiovisual messages, then adds “digital communication, or other representation”. Its definition of the medium speaks of an audio or audiovisual ad. Ask counsel whether a still image is covered.
- **Invented models in the EU.** The European Commission's [guidelines of November 5, 2026](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) say the person in a deep fake doesn't have to be real. It's enough that they could plausibly exist, so a realistic AI model can count if people would wrongly take the image for authentic. The guidelines also give a product example: an AI image in an ad that misleads people about how the product looks. How they apply to one image still depends on that image.
- **AI models on a brand's own product pages in the EU.** The official guides we read don't leave product pages out, and none of them shows a clothing page. The law firm [Eversheds Sutherland](https://www.eversheds-sutherland.com/en/asia/insights/when-must-advertisers-disclose-the-use-of-ai) (July 23, 2026) gives almost that case as an example where a label may be required: a fashion house replaces its models with an AI one, on product pages and in ads. That's a firm's reading, not a ruling.

## Check one ad

The [AI model label checker](https://gordadigitallab.com/ai-model-label-checker/) asks four questions and names the rules to look at. It's free and doesn't save your answers.

## Corrections

If a rule has changed or a row is wrong, open an issue with a link to the law or another official source.

## Who maintains this

[Gorda Digital Lab](https://gordadigitallab.com/), an AI fashion photography studio. We label our own images and needed this table for our work. We aren't lawyers.

## License

The table and text are released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). You can copy them without asking.
