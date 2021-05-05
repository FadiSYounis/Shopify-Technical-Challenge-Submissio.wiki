Question1
> This was the wrong calculation of AOV, which resulted in $3145.13. The latter value was most likely arrived at by mistakenly calculating the total_items with the count() function instead of sum(). Whereas count() will only provide the total count of the number of rows, sum() will more accurately provide the AOV value by adding together all of the values in the total_items column.
 
> To determine the correct Average Order Value (AOV), the reporting metrics are the respective sums of both 'order_amount' and 'total_items':

> oa_sum = data_df['order_amount'].sum()
ti_sum = data_df['total_items'].sum()
Next divide the total order amount (oa_sum) by the total items amount (ti_sum):
AOV = oa_sum/ti_sum
 
> The Average Order Value (AOV) is: $357.92

Question2
> SELECT COUNT(OrderID) FROM Orders JOIN Shippers ON Orders.ShipperID = 	Shippers.ShipperID WHERE ShipperName = "Speedy Express";
54

> SELECT * FROM 
             (SELECT Employees.LastName, Employees.EmployeeID, COUNT(Orders.OrderID) 	
AS "TOTAL ORDERS"
FROM Employees INNER JOIN Orders ON Employees.EmployeeID = Orders.EmployeeID
GROUP BY Employees.LastName, Employees.EmployeeID
ORDER BY "TOTAL ORDERS" desc)
Limit 1;
LastName: Peacock
EmployeeID: 4
Orders: 40

> SELECT Products.ProductName, SUM(OrderDetails.Quantity) AS "OrderAmount"
FROM Orders JOIN Customers ON Customers.CustomerID = Orders.CustomerID
JOIN OrderDetails ON [OrderDetails].OrderID = Orders.OrderID
JOIN Products ON [Products].ProductID = OrderDetails.ProductID WHERE Customers.Country = 'Germany'
GROUP BY OrderDetails.ProductID
ORDER BY OrderAmount DESC
LIMIT 1;

ProductName - Boston Crab Meat




