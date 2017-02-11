`server {`
	`server_name ec2-54-154-211-144.eu-west-1.compute.amazonaws.com;`
	`location / {`
		`proxy_read_timeout      300;`
		`proxy_connect_timeout   300;`
		`proxy_redirect          off;`
		`proxy_set_header        X-Forwarded-Proto $scheme;`
		`proxy_set_header        Host              $http_host;`
		`proxy_set_header        X-Real-IP         $remote_addr;`
		`proxy_set_header        X-Forwarded-For   $proxy_add_x_forwarded_for;`
		`proxy_set_header X-Frame-Options SAMEORIGIN;`
		`proxy_max_temp_file_size 4096m;`
		
		`proxy_pass https://172.31.45.101;`
	`}`
	`listen 443 ssl default_server;`
        `listen [::]:443 ssl default_server;`
	`ssl on;`
	`ssl_certificate /etc/nginx/ssl/nginx.crt;`
        `ssl_certificate_key /etc/nginx/ssl/nginx.key;`
`}`

