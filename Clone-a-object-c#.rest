public static T Clone<T>(T original) where T : class, new()
{
	var ret = new T();
	CopyTo(original, ret);
	return ret;
}

public static void CopyTo<T>(T original, T target) where T : class
{
	foreach (var prop in typeof(T).GetProperties())
	{
		if (!prop.CanWrite || !prop.CanRead) continue;

		var propType = prop.PropertyType;
		if (propType.IsGenericType) propType = propType.GetGenericArguments()[0];
		if (propType.IsArray)
		{
			propType = propType.GetElementType();
		}
		if (propType.IsPrimitive || propType == typeof(string) || propType == typeof(DateTimeOffset) || propType == typeof(DateTime) || propType == typeof(decimal))
		{
			prop.SetValue(target, prop.GetValue(original));
		}
	}
}