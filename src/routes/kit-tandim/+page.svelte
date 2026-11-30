<script lang="ts">
	import { onMount } from 'svelte';
	import StackedTemplate from '$lib/components/templates/stacked/Template.svelte';
	import DrainUpsellModal from '$lib/components/DrainUpsellModal.svelte';
	import { cloudinaryUrl, cloudinarySrcset } from '$lib/utils/images';

	let { data } = $props();

	let showUpsellModal = $state(false);
	let isSubmitting = $state(false);
	let metaPurchaseFired = false;

	let pendingOrderData = $state<{
		orderId: string;
		fullName: string;
		phone: string;
		selectedTier: { id: string | number; price: number; title: string };
		quantity: number;
	} | null>(null);

	onMount(() => {
		if (typeof window !== 'undefined') {
			const fireViewContent = () => {
				if ((window as any).ttq && typeof (window as any).ttq.track === 'function') {
					(window as any).ttq.track('ViewContent', {
						content_id: 'kit-tandim',
						content_type: 'product',
						content_name: 'منظم الحمام الزاوي 4 رفوف',
						quantity: 1,
						price: 199,
						value: 199,
						currency: 'MAD'
					});
					console.log('TikTok Event Fired: ViewContent', {
						content_id: 'kit-tandim',
						content_name: 'منظم الحمام الزاوي 4 رفوف',
						value: 199,
						currency: 'MAD'
					});
					return true;
				}
				return false;
			};

			if (!fireViewContent()) {
				const interval = setInterval(() => {
					if (fireViewContent()) clearInterval(interval);
				}, 100);
				setTimeout(() => clearInterval(interval), 3000);
			}
		}
	});

	// Enforce clean Moroccan phone digits starting with 212 (no '+')
	function formatPhoneDigitsOnly(raw: string): string {
		let digits = String(raw || '').replace(/\D/g, '');
		if (digits.startsWith('00212')) digits = digits.slice(2);
		else if (digits.startsWith('0')) digits = '212' + digits.slice(1);
		else if (digits && !digits.startsWith('212')) digits = '212' + digits;
		return digits;
	}

	// Triggered upon clicking "تأكيد الطلب": Save in memory & open Upsell Modal immediately WITHOUT dispatching to Google Sheets yet!
	function handleOrderPending(orderInfo: {
		fullName: string;
		phone: string;
		selectedTier: { id: string | number; price: number; title: string };
		quantity: number;
	}) {
		const orderId = 'ORD-' + Math.floor(100000 + Math.random() * 900000);
		pendingOrderData = {
			...orderInfo,
			phone: formatPhoneDigitsOnly(orderInfo.phone),
			orderId
		};
		showUpsellModal = true;
	}

	// Upsell Accepted (+29 MAD) -> ONE Single Consolidated Order sent to Google Sheets
	async function handleAcceptUpsell() {
		if (!pendingOrderData || isSubmitting) return;

		const basePrice = Math.round(Number(pendingOrderData.selectedTier.price || 199));
		const finalPrice = Math.round(basePrice + 29);
		const isTwo = pendingOrderData.quantity === 2;
		const baseTitle =
			pendingOrderData.selectedTier.title ||
			(isTwo
				? 'قطعتان + رشاشان هدية مجانية 🎁'
				: 'قطعة واحدة + رشاش هدية مجانية 🎁');
		const finalProductTitle = `${baseTitle} + سدادة وفلتر مصرف الأرضية (29 درهم)`;
		const skuCode = isTwo ? 'KIT-2PC-2GIFT + DRAIN-FILTER' : 'KIT-1PC-GIFT + DRAIN-FILTER';

		await finalizeAndSendOrder(finalProductTitle, finalPrice, true, skuCode);
	}

	// Upsell Declined (Base Order Only) -> ONE Single Consolidated Order sent to Google Sheets
	async function handleDeclineUpsell() {
		if (!pendingOrderData || isSubmitting) return;
		showUpsellModal = false;

		const basePrice = Math.round(Number(pendingOrderData.selectedTier.price || 199));
		const isTwo = pendingOrderData.quantity === 2;
		const baseTitle =
			pendingOrderData.selectedTier.title ||
			(isTwo
				? 'قطعتان + رشاشان هدية مجانية 🎁'
				: 'قطعة واحدة + رشاش هدية مجانية 🎁');
		const skuCode = isTwo ? 'KIT-2PC-2GIFT' : 'KIT-1PC-GIFT';

		await finalizeAndSendOrder(baseTitle, basePrice, false, skuCode);
	}

	// ONE single consolidated dispatch to /api/order (Google Sheets & Git DB)
	async function finalizeAndSendOrder(productTitle: string, totalPrice: number, hasUpsell: boolean, skuCode?: string) {
		if (!pendingOrderData || isSubmitting) return;
		isSubmitting = true;

		const { orderId, fullName, quantity } = pendingOrderData;
		const phone = formatPhoneDigitsOnly(pendingOrderData.phone);
		const intPrice = Math.round(Number(totalPrice));
		const finalSku = skuCode || (quantity === 2 ? 'KIT-2PC-2GIFT' : 'KIT-1PC-GIFT');
		const note = hasUpsell ? 'مع عرض السدادة (+29 درهم)' : '';

		try {
			// Fire Purchase Pixels EXACTLY ONCE with the final consolidated total
			try {
				if (typeof window !== 'undefined' && (window as any).ttq) {
					(window as any).ttq.track('CompletePayment', {
						content_id: 'kit-tandim',
						content_type: 'product',
						content_name: productTitle,
						value: intPrice,
						currency: 'MAD'
					}, {
						event_id: orderId // Guarantees deduplication
					});
				}

				if (typeof window !== 'undefined' && typeof (window as any).gtag === 'function') {
					(window as any).gtag('event', 'conversion', {
						send_to: 'AW-18405009405',
						value: intPrice,
						currency: 'MAD',
						transaction_id: orderId
					});
				}

				if (typeof window !== 'undefined') {
					try {
						const metaKey = `meta_purchase_${orderId}`;
						if (
							!metaPurchaseFired &&
							!sessionStorage.getItem(metaKey) &&
							typeof (window as any).fbq === 'function'
						) {
							metaPurchaseFired = true;
							sessionStorage.setItem(metaKey, 'true');
							(window as any).fbq(
								'track',
								'Purchase',
								{
									value: intPrice,
									currency: 'MAD',
									content_name: productTitle,
									content_type: 'product',
									content_ids: [finalSku],
									num_items: quantity
								},
								{ eventID: orderId }
							);
						}
					} catch (fbErr) {
						console.warn('Meta Purchase tracking non-fatal error:', fbErr);
					}
				}
			} catch (pixelErr) {
				console.warn('Pixel tracking non-fatal error:', pixelErr);
			}

			// 2. Dispatch ONE single consolidated payload to /api/order
			const res = await fetch('/api/order', {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({
					orderId,
					fullName,
					phone,
					sku: finalSku,
					product: productTitle,
					bundle: productTitle,
					productTitle,
					selectedOfferTitle: productTitle,
					price: intPrice,
					totalPrice: intPrice,
					total: intPrice,
					quantity,
					note,
					hasUpsell,
					upsellPrice: hasUpsell ? 29 : 0,
					source: 'kit-tandim'
				})
			});

			const data = await res.json().catch(() => null);
			const returnedOrderId = data?.orderId || orderId;

			// 3. Save latestOrder to localStorage & sessionStorage
			if (typeof window !== 'undefined') {
				sessionStorage.setItem(`order_sent_${returnedOrderId}`, 'true');
				const savedOrder = {
					orderId: returnedOrderId,
					fullName,
					phoneNumber: phone,
					city: 'تأكيد هاتفي',
					address: 'تأكيد هاتفي',
					date: new Date().toLocaleDateString('ar-MA'),
					price: intPrice,
					total: intPrice,
					productTitle,
					offer: productTitle,
					sku: finalSku,
					quantity,
					hasUpsell,
					upsellPrice: hasUpsell ? 29 : 0
				};
				try {
					localStorage.setItem('latestOrder', JSON.stringify(savedOrder));
					sessionStorage.setItem('latestOrder', JSON.stringify(savedOrder));
				} catch (e) {}
			}

			showUpsellModal = false;

			// 4. Wait 350ms buffer then redirect to thank-you page
			await new Promise((resolve) => setTimeout(resolve, 350));
			const thankYouUrl = `/thank-you?orderId=${encodeURIComponent(returnedOrderId)}${hasUpsell ? '&upsell=1' : ''}&total=${intPrice}&name=${encodeURIComponent(fullName)}&phone=${encodeURIComponent(phone)}`;
			window.location.href = thankYouUrl;
		} catch (err) {
			console.error('Finalize order error:', err);
			showUpsellModal = false;
			const thankYouUrl = `/thank-you?orderId=${encodeURIComponent(orderId)}${hasUpsell ? '&upsell=1' : ''}&total=${intPrice}&name=${encodeURIComponent(fullName)}&phone=${encodeURIComponent(phone)}`;
			window.location.href = thankYouUrl;
		} finally {
			isSubmitting = false;
		}
	}



	const HERO_IMAGE_URL =
		'https://res.cloudinary.com/xqjngk8y/image/upload/v1796070531/%D8%A5%D8%B9%D9%84%D8%A7%D9%86_%D9%85%D9%86%D8%B8%D9%85_%D9%84%D9%84%D8%AD%D9%85%D8%A7%D9%85_%D8%A7%D9%84%D8%B0%D9%83%D9%8A.png';

	const heroPreloadUrl = cloudinaryUrl(HERO_IMAGE_URL, 'f_auto,q_auto,w_720');
	const heroPreloadSrcset = cloudinarySrcset(HERO_IMAGE_URL, [480, 720, 960]);
	const heroSizes = '(max-width: 400px) calc(100vw - 16px), 364px';

	const seo = $derived(
		data.product?.published?.seo || {
			metaTitle: 'طقم تنظيم الحمام الذكي المتكامل (بدون ثقب) + رشاش تعزيز ضغط الماء هدية مجانية | Lhamza Shop',
			metaDescription:
				'طقم تنظيم الحمام الذكي بدون ثقب الجدران + رشاش مضاعفة ضغط الماء هدية مجانية. توصيل مجاني لجميع المدن والدفع عند الاستلام بعد المعاينة.',
			noindex: false
		}
	);
</script>

<svelte:head>
	<title>{seo.metaTitle}</title>
	<meta name="description" content={seo.metaDescription} />
	<meta property="og:title" content={seo.metaTitle} />
	<meta property="og:description" content={seo.metaDescription} />
	<meta property="og:image" content={heroPreloadUrl} />
	<link rel="preconnect" href="https://res.cloudinary.com" crossorigin="" />
	<link
		rel="preload"
		as="image"
		href={heroPreloadUrl}
		imagesrcset={heroPreloadSrcset}
		imagesizes={heroSizes}
		fetchpriority="high"
	/>
	{#if seo.noindex}
		<meta name="robots" content="noindex" />
	{/if}
</svelte:head>

<StackedTemplate
	product={data.product}
	settings={data.settings}
	theme={data.theme}
	others={data.others}
	onOrderPending={handleOrderPending}
/>

<DrainUpsellModal
	bind:isOpen={showUpsellModal}
	orderDetails={{
		orderId: pendingOrderData?.orderId || '',
		total: pendingOrderData?.selectedTier?.price || 199,
		phone: pendingOrderData?.phone || '',
		name: pendingOrderData?.fullName || ''
	}}
	onAcceptUpsell={handleAcceptUpsell}
	onDeclineUpsell={handleDeclineUpsell}
/>
