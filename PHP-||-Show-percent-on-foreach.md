`$aux = 0;`
		`foreach ($data as $key => $row) {`
			`$aux++;`
			`$percent =  ($aux*100)/count($data);`
			`echo "Processing ..." . (int)$percent . "%\n";`