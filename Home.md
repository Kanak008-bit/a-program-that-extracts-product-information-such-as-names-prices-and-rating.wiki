Welcome to the a-program-that-extracts-product-information-such-as-names-prices-and-rating wiki!
import requests
from bs4 import BeautifulSoup
import pandas as pd

# URL of the e-commerce site
url = 'https://www.example-ecommerce.com/products'

def scrape_products(url):
    # Send an HTTP request to the URL
    response = requests.get(url)
    
    # Check if the request was successful
    if response.status_code != 200:
        print(f"Failed to retrieve data. HTTP Status code: {response.status_code}")
        return
    
    # Parse the HTML content using BeautifulSoup
    soup = BeautifulSoup(response.text, 'html.parser')
    
    # Find all product containers
    products = soup.find_all('div', class_='product-container')
    
    product_list = []
    
    for product in products:
        # Extract product name
        name = product.find('h2', class_='product-name').text.strip()
        
        # Extract price
        price = product.find('span', class_='price').text.strip()
        
        # Extract rating
        rating = product.find('span', class_='rating').text.strip()
        
        # Append to the list
        product_list.append({
            'Name': name,
            'Price': price,
            'Rating': rating
        })
    
    return product_list

def save_to_csv(product_list, filename='products.csv'):
    # Convert the list of dictionaries to a DataFrame
    df = pd.DataFrame(product_list)
    
    # Save the DataFrame to a CSV file
    df.to_csv(filename, index=False)
    print(f"Data saved to {filename}")

def main():
    # Scrape the product data
    products = scrape_products(url)
    
    if products:
        # Save the data to a CSV file
        save_to_csv(products)

if __name__ == "__main__":
    main()
