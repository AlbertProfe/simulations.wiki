# Project structure


# POM
[pom.xml](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/pom.xml)

- new dependencies: JPA and H2

```xml
<dependency>
	<groupId>com.h2database</groupId>
	<artifactId>h2</artifactId>
	<scope>runtime</scope>
</dependency>
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

# Model

## JPA @ManyToMany

[![](https://mermaid.ink/img/pako:eNqNU01rwzAM_SvGp65rD7uGURhsO21jUHYZuWix2gn8EWylEEr_-5zUjb12sDoHP6T3ZOk53svGKZSVbDSE8Eiw9WBqK-IaI-JdQ49e7I-xYS3X7MluBanLWDuyizhZFrDFIvLlnEawAhqmXZl4ocD3azKdBiZnVyJMOGTa7c6REqBUZs4yLDQ3WZNqf9h4oA_E_Up0J0z4V_FMnWUoMkzFD6VTRRdXutV4BEb1wGeGMRl80tAGLEXpJkqL4_mJcGyh6PXKFiYf-jcweJlX2IJng_a8xx7BP7vOqnHif9sctpSp5V0txXy5jGgeUeFbJRpnGeh04ZNi_ktRjFkqhk8upEFvgFT8p0cPasnfGEeTVYQKN9BprmVtD5EKHbt1bxtZbUAHXMiujfNgegZTFBWx86_poQzbQrZgP507cQ4_mtEKmg?type=png)](https://mermaid.live/edit#pako:eNqNU01rwzAM_SvGp65rD7uGURhsO21jUHYZuWix2gn8EWylEEr_-5zUjb12sDoHP6T3ZOk53svGKZSVbDSE8Eiw9WBqK-IaI-JdQ49e7I-xYS3X7MluBanLWDuyizhZFrDFIvLlnEawAhqmXZl4ocD3azKdBiZnVyJMOGTa7c6REqBUZs4yLDQ3WZNqf9h4oA_E_Up0J0z4V_FMnWUoMkzFD6VTRRdXutV4BEb1wGeGMRl80tAGLEXpJkqL4_mJcGyh6PXKFiYf-jcweJlX2IJng_a8xx7BP7vOqnHif9sctpSp5V0txXy5jGgeUeFbJRpnGeh04ZNi_ktRjFkqhk8upEFvgFT8p0cPasnfGEeTVYQKN9BprmVtD5EKHbt1bxtZbUAHXMiujfNgegZTFBWx86_poQzbQrZgP507cQ4_mtEKmg)