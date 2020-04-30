```php

<?php

error_reporting(E_ALL);
ini_set('display_errors', 1);
set_time_limit(0);
ini_set('memory_limit', '-1');
ini_set('MAX_EXECUTION_TIME', '-1');
set_time_limit(0);
/**
 * Notice: Delete the first line of the spreadsheet (Headers)
 */

require_once 'abstract.php';

class AllProducts extends Mage_Shell_Abstract {

	public function run() {
		ini_set('memory_limit', '-1');

		$products = Mage::getModel('catalog/product')
			->getCollection()
			->addAttributeToFilter('sku', ['nlike' => '%chke%'])
			//->addAttributeToFilter('sku', '5647')
			->addAttributeToSelect([
				'options_container',
				'upc',
				'manufacturer',
				'enable_googlecheckout',
				'use_smd_colorswatch',
				'enable_zoom_plugin',
				'giftwrap',
				'url_key',
				'is_qty_decimal'
			]);

		$aux = 0;
		$csv = [];
		$countProducts = $products->getSize();
		$this->log("Started");
		$this->log("Amount products " . $countProducts);
		foreach ($products as $key => $product) {
			if (!$product) {
				$this->log("Product null " . json_encode($product));
				continue;
			}
			$aux++;
			$productEntity = Mage::getModel('catalog/product')->loadByAttribute('sku', $product->getSku());
			if (!$productEntity) {
				$this->log("productEntity null " . json_encode($product));
				continue;
			}
			if (!$product->getSku()) {
				$this->log("sku not found " . json_encode($product));
				continue;
			}
			$this->log("key: " . $key . "| SKU: " . $product->getSku());
			$stock = Mage::getModel('cataloginventory/stock_item')->loadByProduct($productEntity);

			$this->showStatus($aux, $countProducts, 100, $product->getSku());


			$customOptions = $this->insertCustomOptions($product);

			if (!$customOptions) {
				continue;
			}

			// $csv[$key]['attribute_set_code'] = $this->getAttributeSet($product);
			// $csv[$key]['type'] = $product->getTypeId();
			// $csv[$key]['_super_attribute_option'] = '';
			// $csv[$key]['_super_attribute_code'] = '';
			$csv[$key]['sku'] = $product->getSku();
			$csv[$key]['store_view_code'] = '';
			// $csv[$key]['has_options'] = (int) $product->hasOptions();
			// $csv[$key]['name'] = $this->getAttributeValue($productEntity, 'name');
			// $csv[$key]['image'] = $productEntity->getImage();
			// $csv[$key]['small_image'] = $csv[$key]['image'];
			// $csv[$key]['thumbnail'] = $csv[$key]['image'];
			// $csv[$key]['url_key'] = $this->getAttributeValue($productEntity, 'url_key');
			// $csv[$key]['url_path'] = $csv[$key]['url_key'];
			// $csv[$key]['page_layout'] = '';
			// $csv[$key]['chke_gender'] = '';
			// $csv[$key]['product_options_container'] = $this->getAttributeValue($productEntity, 'options_container');
			// $csv[$key]['upc'] = $product->getUpc() ;
			// $csv[$key]['price'] = $productEntity->getPrice();
			// $csv[$key]['weight'] = $productEntity->getWeight();
			// $csv[$key]['manufacturer'] = $this->getAttributeValue($productEntity, 'manufacturer');
			// $csv[$key]['status'] = $product->getStatus();
			// $csv[$key]['visibility'] = $this->getVisibility($productEntity);
			// $csv[$key]['enable_googlecheckout'] = $product->getData('enable_googlecheckout') == 0 ? 'No' : 'Yes';
			// $csv[$key]['size'] = $this->getAttributeValue($productEntity, 'size');
			// $csv[$key]['use_smd_colorswatch'] = $product->getData('use_smd_colorswatch') == '1' ? 'Yes' : '';
			// $csv[$key]['enable_zoom_plugin'] = $product->getData('enable_zoom_plugin') == '1' ? 'Yes' : '';
			// $csv[$key]['giftwrap'] = $product->getData('giftwrap') == '1' ? 'Yes' : '';
			// $csv[$key]['chke_color_type'] = $this->getAttributeValue($productEntity, 'chke_color_type');
			// $csv[$key]['chke_fabric_content'] = $this->getAttributeValue($productEntity, 'chke_fabric_content');
			// $csv[$key]['chke_garment_type'] = $this->getAttributeValue($productEntity, 'chke_garment_type');
			// $csv[$key]['chke_collection'] = $this->getAttributeValue($productEntity, 'chke_collection');
			// $csv[$key]['chke_color_code'] = $this->getAttributeValue($productEntity, 'chke_color_code');
			// $csv[$key]['smd_colorswatch_product_list'] = $this->getAttributeValue($productEntity, 'smd_colorswatch_product_list');
			// $csv[$key]['description'] = $this->getAttributeValue($productEntity, 'description');
			// $csv[$key]['short_description'] = $this->getAttributeValue($productEntity, 'short_description');
			// $csv[$key]['qty'] =  $stock->getQty();
			// $csv[$key]['min_qty'] = $stock->getMinQty();
			// $csv[$key]['use_config_min_qty'] = $stock->getData('is_qty_decimal');
			// $csv[$key]['is_qty_decimal'] = $stock->getData('is_qty_decimal');
			// $csv[$key]['backorders'] = $stock->getData('backorders');
			// $csv[$key]['use_config_backorders'] = $stock->getData('use_config_backorders');
			// $csv[$key]['min_sale_qty'] = $stock->getData('min_sale_qty');
			// $csv[$key]['use_config_min_sale_qty'] = $stock->getData('use_config_min_sale_qty');
			// $csv[$key]['max_sale_qty'] = $stock->getData('max_sale_qty');
			// $csv[$key]['use_config_max_sale_qty'] = $stock->getData('use_config_max_sale_qty');
			// $csv[$key]['is_in_stock'] = $stock->getData('is_in_stock');
			// $csv[$key]['low_stock_date'] = $stock->getData('low_stock_date');
			// $csv[$key]['notify_stock_qty'] = $stock->getData('notify_stock_qty');
			// $csv[$key]['use_config_notify_stock_qty'] = $stock->getData('use_config_notify_stock_qty');
			// $csv[$key]['manage_stock'] = $this->insertManageStock($productEntity, $stock->getQty());
			// $csv[$key]['use_config_manage_stock'] = $stock->getData('use_config_manage_stock');
			// $csv[$key]['stock_status_changed_auto'] = $stock->getData('stock_status_changed_auto');
			// $csv[$key]['use_config_qty_increments'] = $stock->getData('use_config_qty_increments');
			// $csv[$key]['qty_increments'] = $stock->getData('qty_increments');
			// $csv[$key]['use_config_enable_qty_inc'] = $stock->getData('use_config_enable_qty_inc');
			// $csv[$key]['enable_qty_increments'] = $stock->getData('enable_qty_increments');
			// $csv[$key]['is_decimal_divided'] = $stock->getData('is_decimal_divided');
			// $csv[$key]['stock_status_changed_automatically'] = $stock->getData('stock_status_changed_automatically');
			// $csv[$key]['use_config_enable_qty_increments'] =$stock->getData('use_config_enable_qty_increments');
			// $csv[$key]['product_name'] = $csv[$key]['name'];
			// $csv[$key]['store_id'] = '0';
			// $csv[$key]['product_type'] = $product->getTypeId();
			// $csv[$key]['product_status_changed'] = $productEntity->getData('product_status_changed');
			// $csv[$key]['product_changed_websites'] = $productEntity->getData('product_changed_websites');
			// $csv[$key]['meta_title'] = $this->getAttributeValue($productEntity, 'meta_title');
			// $csv[$key]['meta_description'] = $this->getAttributeValue($productEntity, 'meta_description');
			// $csv[$key]['custom_design'] = $this->getAttributeValue($productEntity, 'custom_design');
			// $csv[$key]['image_label'] = $this->getAttributeValue($productEntity, 'image_label');
			// $csv[$key]['small_image_label'] = $this->getAttributeValue($productEntity, 'small_image_label');
			// $csv[$key]['thumbnail_label'] = $this->getAttributeValue($productEntity, 'thumbnail_label');
			// $csv[$key]['country_of_manufacture'] = $this->getAttributeValue($productEntity, 'country_of_manufacture');
			// $csv[$key]['msrp_enabled'] = $this->getAttributeValue($productEntity, 'msrp_enabled');
			// $csv[$key]['msrp_display_actual_price_type'] = $this->getAttributeValue($productEntity, 'msrp_display_actual_price_type');
			// $csv[$key]['gift_message_available'] = $this->getAttributeValue($productEntity, 'gift_message_available');
			// $csv[$key]['special_price'] = $this->getAttributeValue($productEntity, 'special_price');
			// $csv[$key]['cost'] = $this->getAttributeValue($productEntity, 'cost');
			// $csv[$key]['msrp'] = $this->getAttributeValue($productEntity, 'msrp');
			// $csv[$key]['personalize'] = $this->getAttributeValue($productEntity, 'personalize');
			// $csv[$key]['hide_default_stock_status'] = $this->getAttributeValue($productEntity, 'hide_default_stock_status');
			// $csv[$key]['special_to_date'] = $this->getAttributeValue($productEntity, 'special_to_date');
			// $csv[$key]['news_to_date'] = $this->getAttributeValue($productEntity, 'news_to_date');
			// $csv[$key]['custom_design_from'] = $this->getAttributeValue($productEntity, 'custom_design_from');
			// $csv[$key]['custom_design_to'] = $this->getAttributeValue($productEntity, 'custom_design_to');
			// $csv[$key]['rmed_bestsell_from_date'] = $this->getAttributeValue($productEntity, 'rmed_bestsell_from_date');
			// $csv[$key]['rmed_bestsell_to_date'] = $this->getAttributeValue($productEntity, 'rmed_bestsell_to_date');
			// $csv[$key]['meta_keyword'] = $this->getAttributeValue($productEntity, 'meta_keyword');
			// $csv[$key]['custom_layout_update'] = $this->getAttributeValue($productEntity, 'custom_layout_update');
			// $csv[$key]['length'] = $this->getAttributeValue($productEntity, 'length');
			// $csv[$key]['is_recurring'] = $this->getAttributeValue($productEntity, 'is_recurring');
			// $csv[$key]['samples_title'] = $this->getAttributeValue($productEntity, 'samples_title');
			// $csv[$key]['links_title'] = $this->getAttributeValue($productEntity, 'links_title');
			// $csv[$key]['gender'] = $this->getAttributeValue($productEntity, 'gender');
			// $csv[$key]['age_group'] = $this->getAttributeValue($productEntity, 'age_group');
			// $csv[$key]['color'] = $this->getAttributeValue($productEntity, 'color');
			// $csv[$key]['lit_stethoscope_tubing_colors'] = $this->getAttributeValue($productEntity, 'lit_stethoscope_tubing_colors');
			// $csv[$key]['adc_color'] = $this->getAttributeValue($productEntity, 'adc_color');
			// $csv[$key]['greys_scrubs_color'] = $this->getAttributeValue($productEntity, 'greys_scrubs_color');
			// $csv[$key]['icu_color'] = $this->getAttributeValue($productEntity, 'icu_color');
			// $csv[$key]['landau_color'] = $this->getAttributeValue($productEntity, 'landau_color');
			// $csv[$key]['medcouture_color'] = $this->getAttributeValue($productEntity, 'medcouture_color');
			// $csv[$key]['badgereels'] = $this->getAttributeValue($productEntity, 'badgereels');
			// $csv[$key]['breast_cancer_scrub_print'] = $this->getAttributeValue($productEntity, 'breast_cancer_scrub_print');
			// $csv[$key]['nrg_color'] = $this->getAttributeValue($productEntity, 'nrg_color');
			// $csv[$key]['peaches_color'] = $this->getAttributeValue($productEntity, 'peaches_color');
			// $csv[$key]['scrubs_of_key_west_color'] = $this->getAttributeValue($productEntity, 'scrubs_of_key_west_color');
			// $csv[$key]['shoe_color'] = $this->getAttributeValue($productEntity, 'shoe_color');
			// $csv[$key]['shoe_size'] = $this->getAttributeValue($productEntity, 'shoe_size');
			// $csv[$key]['ultrascope_head'] = $this->getAttributeValue($productEntity, 'ultrascope_head');
			// $csv[$key]['ultrascope_tubing'] = $this->getAttributeValue($productEntity, 'ultrascope_tubing');
			// $csv[$key]['urbane_scrubs_color'] = $this->getAttributeValue($productEntity, 'urbane_scrubs_color');
			// $csv[$key]['workwear_scrubs_color'] = $this->getAttributeValue($productEntity, 'workwear_scrubs_color');
			// $csv[$key]['dickies_solids_color'] = $this->getAttributeValue($productEntity, 'dickies_solids_color');
			// $csv[$key]['tab_document_site'] = $this->getAttributeValue($productEntity, 'tab_document_site');
			// $csv[$key]['tab_video_site'] = $this->getAttributeValue($productEntity, 'tab_video_site');
			// $csv[$key]['engraving_info_block'] = $this->getAttributeValue($productEntity, 'engraving_info_block');
			// $csv[$key]['recurring_profile'] = $this->getAttributeValue($productEntity, 'recurring_profile');
			// $csv[$key]['gift_template_ids'] = '';//$this->getAttributeValue($productEntity, 'gift_template_ids');
			// $csv[$key]['gift_code_sets'] = '';//$this->getAttributeValue($productEntity, 'gift_code_sets');
			// $csv[$key]['gift_value'] = $this->getAttributeValue($productEntity, 'gift_value');
			// $csv[$key]['gift_type'] = $this->getAttributeValue($productEntity, 'gift_type');
			// $csv[$key]['gift_dropdown'] = $this->getAttributeValue($productEntity, 'gift_dropdown');
			// $csv[$key]['gift_price_type'] = $this->getAttributeValue($productEntity, 'gift_price_type');
			// $csv[$key]['categories'] = $this->insertCategoryNameIntoArray($product->getSku());
			// $csv[$key]['_super_products_sku'] = $this->insertParentIdIntoArray($productEntity);
			$csv[$key]['custom_options'] = $customOptions;
		}

		$this->createCSV($csv);
	}

	public function log($text) {
		Mage::log($text, null, 'all_products.log', true);
	}

	public function insertCustomOptions($product) {
		ini_set('memory_limit', '-1');
		$data = '';
		$product = Mage::getModel('catalog/product')->load($product->getEntityId());
		if ($product->getOptions() == 'No') {
			return '';
		}

		foreach ($product->getOptions() as $option) {
			if ($option->getType() === 'field') {
					$data.="name=" . $option->getTitle();
					$data.=",type=" . $option->getType();
					$data.=",price=" . $option->getPrice();
					$data.=",price_type=" . $option->getPriceType();
					$data.=",max_characters=" . $option->getData('max_characters');
					$data.="|";
			} else {
				foreach ($option->getValues() as $value) {

					$data.="name=" . $option->getTitle();
					$data.=",type=" . $option->getType();
					$data.=",required=0";
					$data.=",price=" . $value->getPrice();
					$data.=",price_type=" . $value->getPriceType();
					$data.=",sku=" . $value->getSku();
					$data.=",option_title=" . str_replace(',', "\,", $value->getTitle());
					$data.="|";
				}
			}
		}

		return mb_substr($data, 0, -1);
	}

	public function insertParentIdIntoArray($product) {
		$parentProducts = $this->getParentIds($product);

		if (count($parentProducts) == 0) {
			return '';
		}

		$parentCollection = Mage::getModel('catalog/product')->load($parentProducts[0]);
		return $parentCollection->getSku();
	}

	public function insertCategoryNameIntoArray($sku) {
		$value = $this->getCategoryNameBySku($sku);
		return substr($value, 0, 1) === '/' || substr($value, 0, 1) === ',' ? substr($value, 1) : $value;
	}

	public function getCategoryNameBySku($sku) {
		$product = Mage::getModel('catalog/product')->loadByAttribute('sku', $sku);

		if ($product->getTypeId() == 'simple') {
			$parentProducts = $this->getParentIds($product);

			if (count($parentProducts) == 0) {
				$productIds = $product->getCategoryIds();
				if (count($productIds) == 0) {
					return "Uncategorized";
                }

                $categoriesPath = '';
                foreach ($productIds as $categoryId) {
                    $category = Mage::getModel('catalog/category')->load($categoryId);
                    $categoriesPath .= ',' . $this->getCategoryName(explode('/', $category->getPath()));
                }

                return $categoriesPath;
			}

			$parent = Mage::getModel('catalog/product')->load($parentProducts[0]);
			$parentIds = $parent->getCategoryIds();
			if (count($parentIds) == 0) {
				return "Uncategorized";
            }

            $categoriesPath = '';
            foreach ($parentIds as $categoryId) {
                $category = Mage::getModel('catalog/category')->load($categoryId);
                $categoriesPath .= ',' . $this->getCategoryName(explode('/', $category->getPath()));
            }

            return $categoriesPath;
		}

		$productIds = $product->getCategoryIds();
		if (count($productIds) == 0) {
			return "Uncategorized";
        }

		$categoriesPath = '';
        foreach ($productIds as $categoryId) {
            $category = Mage::getModel('catalog/category')->load($categoryId);
            $categoriesPath .= ',' . $this->getCategoryName(explode('/', $category->getPath()));
        }

        return $categoriesPath;
	}

	public function getCategoryName($categoryIds) {
		$categoryNames = '';
		foreach ($categoryIds as $categoryId) {
			if (is_numeric($categoryId)) {
				$categoryModel = Mage::getModel('catalog/category');
				$category = $categoryModel->load($categoryId);
				$categoryNames.= str_replace('Product Catalog', 'Default Category', $category->getName()) . '/';
			}
		}
		$string = mb_substr($categoryNames, 0, -1);
		return substr($string, 1);
	}

	public function getParentIds($product) {
		return Mage::getModel('catalog/product_type_configurable')->getParentIdsByChild($product->getId());;
	}

	public function insertManageStock($product, $qty) {
		if ($qty < 1) {
			return 0;
		}
		return $product->getStockItem()->getManageStock();
	}

	public function getAttributeValue($productEntity, $attribute) {
		return $productEntity
			->getResource()
			->getAttribute($attribute)
			->getFrontend()
			->getValue($productEntity);
	}

	public function getVisibility($product) {
		if ($product->getVisibility() == 1) {
			return 'Not Visible Individually';
		}
		if ($product->getVisibility() == 2) {
			return 'Catalog';
		}
		if ($product->getVisibility() == 3) {
			return 'Search';
		}
		if ($product->getVisibility() == 4) {
			return 'Catalog, Search';
		}
		return '';
	}

	public function getAttributeSet($product) {
		$model = Mage::getModel('eav/entity_attribute_set');
		$attributeSetId = $product->getAttributeSetId();
		$attribute = $model->load($attributeSetId);

		return $attribute->getAttributeSetName();
	}

	function showStatus($done, $total, $size=30, $sku) {
		static $start_time;

		if($done > $total) return;

		if(empty($start_time)) $start_time=time();
		$now = time();

		$perc=(double)($done/$total);

		$bar=floor($perc*$size);

		$status_bar="\r[";
		$status_bar.=str_repeat("=", $bar);
		if ($bar<$size){
			$status_bar.=">";
			$status_bar.=str_repeat(" ", $size-$bar);
		} else {
			$status_bar.="=";
		}

		$disp = number_format($perc*100, 0);

		$status_bar.="] $disp%  $done/$total";

		$rate = ($now-$start_time)/$done;
		$left = $total - $done;
		$eta = round($rate * $left, 2);

		$elapsed = $now - $start_time;

		$status_bar.= "remaining: ".number_format($eta)." sec.  elapsed: ".number_format($elapsed)." sec.";

		echo "[$sku] $status_bar  ";

		flush();

		if($done == $total) {
			echo "\n";
		}
	}

	public function createCSV($data) {
		$file = fopen('finished.csv', 'w');
		$aux = 0;
		foreach ($data as $header => $row) {
			$aux++;
			if ($aux == 1) {
				fputcsv($file, array_keys($row));
				fputcsv($file, $row);
			} else {
				fputcsv($file, $row);
			}
		}

		fclose($file);
		echo "\n\n\nFile created at http://172.17.0.1/finished.csv\n";
	}
}

$shell = new AllProducts();
$shell->run();
```